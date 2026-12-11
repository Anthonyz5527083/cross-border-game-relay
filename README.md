<div align="center">

# cross-border-game-relay

**A UDP relay in Hong Kong for a Palworld server in Guangzhou: Sydney → Guangzhou went from 382 ms / 12% packet loss to 130–175 ms / 0%**

[中文](README.zh-CN.md) · English

</div>

Write-up and operations runbook for a small piece of production infrastructure I built and run. A `gost` relay in Hong Kong forwards UDP/8211 for a Palworld client in Sydney, so the traffic goes around a congested carrier interconnect in Europe.

## Results

| Metric | Before | After |
|---|---|---|
| End-to-end RTT | 382 ms | 130–175 ms |
| **Packet loss** | **12%** | **0%** |
| Sydney → Hong Kong | — | 117 ms, 0% loss |
| Hong Kong → Guangzhou | — | 11.3 ms, 0.022 ms mdev, 0% loss |
| Cost | — | ~40 CNY / month |

Held through weekend peak hours.

Packet loss was the metric that mattered, not latency. 0% loss at 175 ms plays better than 12% loss at 130 ms. At 60 ticks per second a frame is 16.7 ms, so the ±40 ms of residual jitter is close to imperceptible; a 12% loss rate is not.

## Path

```mermaid
flowchart TB
  subgraph before["Before · 382 ms, 12% loss"]
    direction LR
    s1[Sydney] --> p1[Perth] --> sg[Singapore] --> ma[Marseille] --> pa[Paris] --> fr["Frankfurt<br/>Cogent ↔ China Telecom"] --> g1[Guangzhou]
  end
  subgraph after["After · 130–175 ms, 0% loss"]
    direction LR
    s2[Sydney] -- "117 ms · submarine cable" --> hk["Hong Kong<br/>gost relay · UDP/8211"] -- "11.3 ms · private backbone" --> g2[Guangzhou]
  end
  before ~~~ after
```

**The problem.** Players in Sydney saw sustained packet loss and latency that made the game unplayable, while domestic players on the same Guangzhou server were fine, so the problem was on a path segment only the Sydney client used. MTR over several hundred probes traced the route. The loss started at the Cogent ↔ China Telecom interconnect in Frankfurt and persisted to the final hop. Cogent and China Telecom do not peer in Asia, so Cogent's route to Chinese destinations hands off in Europe. This is peering economics, and no client-side setting could change it.

**The fix.** Hong Kong sits on direct submarine cable from Sydney, and the origin's provider operates a private cross-border backbone into Guangzhou. The relay is `gost` on a 2 vCPU / 1 GB instance, forwarding UDP/8211. It holds no state and runs no game logic; it is a pipe whose only job is to change which path the packets take. It serves the client in Sydney; domestic players connect to `<ORIGIN_IP>:8211` directly.

## Deploying the relay

The unit file is [`systemd/gost-palworld.service`](systemd/gost-palworld.service). Replace `<ORIGIN_IP>` with the game server's address first:

```ini
ExecStart=/usr/local/bin/gost -L=udp://:8211/<ORIGIN_IP>:8211?ttl=300s
Restart=always
RestartSec=3
User=nobody
```

```bash
sudo cp gost-palworld.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now gost-palworld
```

```bash
systemctl status gost-palworld     # service state + recent log
sudo ss -ulnp | grep 8211          # confirm the socket is bound
ping -c 30 <ORIGIN_IP>             # cross-border leg health
```

In game, the Sydney client connects to `<RELAY_IP>:8211`. Open UDP/8211 in the cloud provider's firewall; the other settings are in the runbook.

## Three problems that all looked like "lag"

Three different problems produced the same complaint.

| | When it shows up | Cause | Fix |
|---|---|---|---|
| **1. Path loss** | Constant, only the Sydney client, whatever anyone is doing in game | The Cogent ↔ China Telecom interconnect | The relay |
| **2. Replication bursts** | Only while flying or grappling | Fast movement pulls many actors into relevance at once; the replication spike hits Unreal Engine's per-client rate limit and the origin's 6 Mbps egress | Origin engine config |
| **3. Server tick instability** | Server FPS swinging between 20 and 60 | CPU saturation on the 2-core origin host, which already sat at 60–90% | Reduce simulated entity load: base Pal counts and dropped-item persistence |

For 2, loss tied to specific player actions points away from the link, since a link fault does not depend on what you are doing. A domestic player, with no relay and no international segment, flew the same route and reproduced it.

For 3, raising `NetServerMaxTickRate=120` would have made it worse.

<details>
<summary><b>Latency went from 130 ms to 177 ms after the move to systemd</b></summary>

Partway through, latency appeared to jump from 130 ms to 177 ms right after I moved the relay from a manually launched process to a systemd unit. The obvious reading was that systemd had introduced overhead. It had not: systemd is a way to start a process and touches nothing on the data path.

The real cause was the reconnect that the migration required. Backbone routers spread traffic across parallel links by hashing the 5-tuple, which pins any single flow to one path for its lifetime, hence the very low jitter within a session. A reconnect draws a new source port, re-hashes, and can land the flow on a path tens of milliseconds away. That is also why in-game RTT settles into distinct tiers around 130 / 145 / 175 ms rather than varying continuously, and why reconnecting a few times is a legitimate way to get a better one.

The change and the symptom were correlated; one did not cause the other.

</details>

## Repository contents

| File | What it is |
|---|---|
| [`RUNBOOK.md`](RUNBOOK.md) | Operations runbook: health baselines, triage order, fault isolation, maintenance |
| [`RUNBOOK.zh-CN.md`](RUNBOOK.zh-CN.md) | The same runbook in Chinese (original) |
| [`docs/path-analysis.md`](docs/path-analysis.md) | Route comparison and MTR interpretation rules |
| [`systemd/gost-palworld.service`](systemd/gost-palworld.service) | The unit file |

Server addresses in this repository are placeholders (`<RELAY_IP>`, `<ORIGIN_IP>`).

## How the conclusions were reached

The full method is in [`docs/path-analysis.md`](docs/path-analysis.md).

1. **Verify the line before deploying on it.** Test a new host on arrival; if the route is bad, return it rather than building on it.
2. **Measure a baseline and an incident.** A single reading proves nothing.
3. **Use enough samples.** An 8-packet MTR will lie. Use hundreds.
4. **Read MTR correctly.** Only loss that begins at a hop *and persists through the final hop* is real. Loss at an intermediate hop alone is ICMP rate limiting. Judge by the last hop.
5. **Change one variable. Split the suspects.** "Who is affected and who is not" is the fastest cut available.
6. **Correlation is not causation.** See the systemd story above.
7. **Measurements taken under a game accelerator are void.** It hijacks the game process only; ICMP still takes the old path, so the numbers describe a route the game is not using.
