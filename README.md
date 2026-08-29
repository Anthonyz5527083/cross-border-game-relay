# Cross-Border Game Server Relay

Cutting a Sydney → Guangzhou game path from **382 ms / 12% packet loss** to
**130–175 ms / 0% packet loss** by routing around a carrier interconnect that
does not exist where the traffic needed it.

This repository is the write-up and the operations runbook for a small piece of
production infrastructure I built and run: a UDP relay in Hong Kong that carries
Palworld game traffic from a client in Sydney to a dedicated server in Guangzhou.

---

## The problem

Players in Sydney connecting to the Guangzhou server saw sustained packet loss and
latency that made the game unplayable. Domestic players on the same server were fine.

That asymmetry was the first clue: whatever was wrong lived on a path segment only
the Sydney client used.

MTR over several hundred probes traced the actual route:

```
Sydney → Perth → Singapore → Marseille → Paris → Frankfurt → Guangzhou
```

Traffic to a server in the same hemisphere was crossing two oceans. The loss appeared
at the Cogent ↔ China Telecom interconnect in Frankfurt and persisted to the final hop.

**Root cause: Cogent and China Telecom do not peer in Asia.** Cogent's route to Chinese
destinations hands off in Europe. This is peering economics, not a fault — nothing was
broken, nothing was going to get fixed, and no client-side setting could change it.

Measured baseline: **382 ms RTT, 12% packet loss.**

## The fix

If the international transit segment is the problem, remove it from the path.

Hong Kong sits on direct submarine cable from Sydney, and the origin's provider
operates a private cross-border backbone into Guangzhou. A relay in Hong Kong
splits one bad path into two good ones:

```
Sydney ──117 ms, submarine cable──► Hong Kong ──11.3 ms, private backbone──► Guangzhou
```

The relay is `gost` forwarding UDP/8211, on a 2 vCPU / 1 GB instance. It is not a game
server — it holds no state and runs no game logic. It is a pipe whose only job is to
change which path the packets take.

## Results

| Metric | Before | After |
|---|---|---|
| End-to-end RTT | 382 ms | 130–175 ms |
| **Packet loss** | **12%** | **0%** |
| Sydney → Hong Kong | — | 117 ms, 0% loss |
| Hong Kong → Guangzhou | — | 11.3 ms, 0.022 ms mdev, 0% loss |
| Cost | — | ~40 CNY / month |

Held through weekend peak hours.

**Packet loss is the metric that mattered, not latency.** 0% loss at 175 ms plays better
than 12% loss at 130 ms. At 60 ticks per second a frame is 16.7 ms, so the ±40 ms of
residual jitter is close to imperceptible; a 12% loss rate is not.

---

## Three failure modes that all looked like "lag"

Most of the work was not building the relay. It was telling apart three different problems
that produced the same complaint.

**1. Path loss** — constant, affects only the Sydney client, independent of what anyone is
doing in game. Fixed by the relay.

**2. Replication bursts** — loss that appears only during flying or grappling. The tell is
that it is bound to *specific player actions*: a link fault does not care what you are doing.
Fast movement pulls many actors into relevance at once, and the resulting replication spike
hits Unreal Engine's per-client rate limit and the origin's 6 Mbps egress. Confirmed by
having a domestic player — no relay, no international segment — fly the same route and
reproduce it. Fixed in the origin's engine config, not on the relay.

**3. Server tick instability** — server FPS swinging between 20 and 60. Traced to CPU
saturation on the 2-core origin host, which already sat at 60–90%. The tempting fix
(`NetServerMaxTickRate=120`) would have made it worse. Mitigated by reducing simulated
entity load — base Pal counts and dropped-item persistence — instead of asking the host
for more work.

---

## One mistake worth documenting

Partway through, latency appeared to jump from 130 ms to 177 ms right after I moved the
relay from a manually launched process to a systemd unit. The obvious reading was that
systemd had introduced overhead.

It had not. systemd is a way to start a process; it touches nothing on the data path.

The real cause was the reconnect that the migration required. Backbone routers spread
traffic across parallel links by hashing the 5-tuple, which pins any single flow to one
path for its lifetime — hence the very low jitter within a session — but a reconnect draws
a new source port, re-hashes, and can land the flow on a path tens of milliseconds away.
That is also why in-game RTT settles into distinct tiers around 130 / 145 / 175 ms rather
than varying continuously, and why reconnecting a few times is a legitimate way to get a
better one.

The change and the symptom were correlated. One did not cause the other.

---

## Repository contents

| File | What it is |
|---|---|
| [`RUNBOOK.md`](RUNBOOK.md) | Operations runbook: health baselines, triage order, fault isolation, maintenance |
| [`RUNBOOK.zh-CN.md`](RUNBOOK.zh-CN.md) | The same runbook in Chinese (original) |
| [`docs/path-analysis.md`](docs/path-analysis.md) | Route comparison and MTR interpretation rules |
| [`systemd/gost-palworld.service`](systemd/gost-palworld.service) | The unit file |

Server addresses in this repository are placeholders (`<RELAY_IP>`, `<ORIGIN_IP>`).

---

## How the conclusions were reached

The methodology mattered more than any single command, so it is written down in
[`docs/path-analysis.md`](docs/path-analysis.md). In short:

1. **Verify the line before deploying on it.** Test a new host on arrival; if the route is
   bad, return it rather than building on it.
2. **Measure a baseline and an incident.** A single reading proves nothing.
3. **Use enough samples.** An 8-packet MTR will lie. Use hundreds.
4. **Read MTR correctly.** Only loss that begins at a hop *and persists through the final
   hop* is real. Loss at an intermediate hop alone is ICMP rate limiting. Judge by the last hop.
5. **Change one variable. Split the suspects.** "Who is affected and who is not" is the
   fastest cut available.
6. **Correlation is not causation** — see above.
7. **Measurements taken under a game accelerator are void.** It hijacks the game process
   only; ICMP still takes the old path, so the numbers describe a route the game is not using.
