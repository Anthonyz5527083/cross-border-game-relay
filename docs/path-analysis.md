# Path analysis and measurement method

## The two routes

**Before — Cogent transit via Europe**

```
Sydney (client)
  → Perth
  → Singapore
  → Marseille
  → Paris
  → Frankfurt          ← Cogent ↔ China Telecom interconnect: loss starts here
  → China Telecom
  → Guangzhou (origin)
```

382 ms RTT, 12% packet loss.

Cogent does not peer with China Telecom in Asia, so its route to Chinese destinations
hands off in Europe. The interconnect is congested rather than broken. Because the cause
is a commercial peering arrangement between two carriers, there is no client-side
configuration that improves it and no reason to expect it to change.

**After — relay in Hong Kong**

```
Sydney (client)
  → Hong Kong (relay)       117 ms   direct submarine cable, 0% loss
  → Guangzhou (origin)      11.3 ms  private cross-border backbone,
                                     0.022 ms mdev, 0% loss
```

The international transit segment is gone from the path entirely. Both remaining legs are
on infrastructure whose operators have a direct commercial interest in them performing.

## Who should use the relay

Only clients whose path to the origin is bad — in this deployment, the one in Sydney.

Domestic clients already have a clean domestic route. Sending them through Hong Kong adds
distance for no benefit and turns the relay into a single point of failure for people who
never needed it. They connect to the origin directly.

## Health baselines

Compare against these; act on deviation, not on absolute numbers.

| Signal | Baseline | Notes |
|---|---|---|
| Sydney → relay | 117 ms, 0% loss | Direct submarine cable |
| Relay → origin | 11.3 ms, 0.022 ms mdev, 0% loss | Private backbone; as stable as a LAN |
| In-game RTT | Tiers around 130 / 145 / 175 ms | ECMP flow hashing, see below |
| **In-game packet loss** | **0%** | The metric that matters |
| Relay CPU / memory | Near idle | Forwarding one session costs nothing |

**Triage priority: loss before latency.**

## Why in-game RTT lands in tiers

There are multiple parallel links between Sydney and Hong Kong. Backbone routers spread
load across them by hashing the 5-tuple (source IP, destination IP, protocol, source port,
destination port), which pins each flow to one link for its lifetime.

Consequences:

- Within a session, jitter is very low — the flow is not moving between paths.
- Across sessions, RTT can differ by tens of milliseconds — a reconnect draws a new source
  port and re-hashes onto a possibly different link.
- A client cannot pin a path. Reconnecting a few times and keeping a good draw is the only
  available lever.

This mechanism is also what produced the false causal inference described in the README.

## MTR interpretation rules

1. Real loss **starts at a hop and persists through every hop after it**, including the last.
2. Loss shown at an intermediate hop but *not* at subsequent hops is ICMP rate limiting on
   that router's control plane. It is not forwarding loss. Ignore it.
3. **Judge by the final hop.** That is the only number describing end-to-end delivery.
4. Sample size decides whether the output means anything. Eight packets is noise; use
   hundreds.

## Measurement hygiene

- **Exit any game accelerator before measuring.** These tools hijack the game process only.
  ICMP continues over the original route, so ping and MTR will describe a path the game is
  not using.
- Take a baseline while healthy and a second reading during the incident. A lone measurement
  during an outage cannot distinguish "degraded" from "always been this way".
- Change one variable at a time.
- Split the suspect set by asking who is affected and who is not. Here, "did the domestic
  player drop at the same moment?" separates a shared-segment fault (relay, cross-border leg,
  origin) from a fault in the path only one client uses.
- Cloud consoles and clients often report different timezones. Convert before correlating
  a graph with an event.
