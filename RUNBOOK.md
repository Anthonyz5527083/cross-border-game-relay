# Runbook — Hong Kong UDP relay

**Host:** 2 vCPU / 1 GB / 200 Mbps unmetered, Ubuntu 24.04 LTS, ~40 CNY/month
**Role:** UDP relay carrying Palworld traffic from a Sydney client to a Guangzhou origin
**Access:** `ssh ubuntu@<RELAY_IP>` — key authentication only, password login disabled

---

## 1. What this host is for

**It is not a game server. It is a pipe.** 1 GB of memory cannot run a Palworld dedicated
server; the entire value of this host is that it buys a better cross-border path. See the
[README](README.md) for the route analysis.

**It serves exactly one client: the player in Sydney.** Domestic players connect to
`<ORIGIN_IP>:8211` directly. Routing them through Hong Kong is strictly worse for them and
makes this host a shared point of failure for people who do not need it.

## 2. Configuration

### Service

`/etc/systemd/system/gost-palworld.service` — see [`systemd/`](systemd/gost-palworld.service).

| Setting | Purpose |
|---|---|
| `-L=udp://:8211/<ORIGIN_IP>:8211` | Listen on UDP/8211, forward to the origin on the same port |
| `ttl=300s` | UDP session idle timeout. Never reached while playing; idling 5+ minutes then reconnecting is expected |
| `Restart=always`, `RestartSec=3` | Process death is recovered in 3 seconds |
| `User=nobody` | Forwarding a high port needs no privilege |

### Firewall

At the cloud provider's edge:

| Protocol | Port | Purpose |
|---|---|---|
| TCP | 22 | SSH |
| ICMP | — | ping / MTR measurement |
| UDP | 8211 | Game traffic |

Host `ufw` is deliberately left inactive. **One firewall layer, not two** — two rule sets
that disagree produce failures that are hard to attribute.

## 3. Routine checks

```bash
systemctl status gost-palworld     # service state + recent log; usually the whole story
journalctl -u gost-palworld -f     # live log
sudo ss -ulnp | grep 8211          # confirm the socket is bound
ping -c 30 <ORIGIN_IP>             # cross-border leg health — the key signal
htop                               # resource overview
```

From the client:

```
ping <RELAY_IP> -n 30              # the Sydney → Hong Kong leg
```

Provider console → instance → monitoring: CPU, memory, bandwidth, traffic. **This host runs
near idle; flat graphs are the correct reading, not a broken collector.**

## 4. Health baselines

See [`docs/path-analysis.md`](docs/path-analysis.md) for the full table and reasoning.

Short version: Sydney → relay 117 ms, relay → origin 11.3 ms, **in-game packet loss 0%**.
Triage loss before latency.

## 5. Known behaviours

### In-game RTT moves between 130 / 145 / 175 ms

Expected. ECMP flow hashing pins each session to one of several parallel Sydney–Hong Kong
links; a reconnect re-hashes. Reconnect a few times to draw a better one. Full explanation
in [`docs/path-analysis.md`](docs/path-analysis.md).

### Brief loss while flying or grappling

Expected, and not caused by this host. Fast movement pulls many actors into relevance and
produces a replication spike that exceeds Unreal Engine's per-client rate limit and the
origin's 6 Mbps egress.

*Discriminator:* loss bound to a specific action is a traffic-shape problem, not a path
problem — a link fault does not care what the player is doing.

*Confirm:* have a domestic player, who has neither the relay nor an international segment,
fly the same route. If they also drop, it is entirely origin-side.

*Fix (on the origin, not here):* raise `MaxClientRate`, `MaxInternetClientRate` and
`ConfiguredInternetSpeed` in `Engine.ini`. **Do not set `NetServerMaxTickRate=120`** — the
origin's 2 cores already run at 60–90%; asking for double the ticks makes it worse.

### Server FPS swinging between 20 and 60

Origin CPU saturation, unrelated to this host. Mitigated by reducing simulated entity load
(base Pal counts, dropped-item persistence) rather than by raising the tick rate.

### Restarting the service disconnects players

`systemctl restart` drops every UDP session mapping. Check that nobody is mid-fight before
changing configuration.

## 6. Triage

### Cannot connect

1. `systemctl status gost-palworld` — is it running? Check the `Active: ... since` timestamp
2. `sudo ss -ulnp | grep 8211` — is the socket bound?
3. `ping -c 10 <ORIGIN_IP>` — is the cross-border leg up?
4. Provider console — is the UDP/8211 rule still present?
5. Connect to `<ORIGIN_IP>:8211` directly — if that works, the fault is here; if it does not,
   the fault is at the origin

### Disconnects — split the suspects

**First question: did the domestic player drop in the same second?**

| | Suspect set | Next step |
|---|---|---|
| Only the Sydney client | The segments only that client uses: home → relay, or the client itself | Read the disconnect: an engine crash points at the client; "connection timeout" with the process alive points at the network — usually a mid-session route change. Reconnecting immediately is the fix; track *frequency*, since one per evening is background noise |
| Everyone | The shared segments: relay, cross-border leg, origin | Check whether `Active: ... since` matches the disconnect (the relay restarted); check origin CPU and memory for that minute |

Cloud consoles and the client may report different timezones. Convert before correlating.

## 7. Maintenance

```bash
# apply a configuration change
sudo nano /etc/systemd/system/gost-palworld.service
sudo systemctl daemon-reload && sudo systemctl restart gost-palworld

# control
sudo systemctl stop|start|restart gost-palworld

# system updates — this host carries no compatibility constraints
sudo apt update && sudo apt upgrade -y

# upgrade gost: fetch the release, replace /usr/local/bin/gost, restart
gost -V
```

## 8. Capacity

1 GB of memory and unmetered 200 Mbps suits **several small things, not one large one**.
Reasonable additions: a personal site, uptime monitoring, cron jobs, an iperf3 endpoint,
network probes.

**Not viable:** a Palworld dedicated server. It needs 8 GB to start.

## 9. Open questions

**Whether to move the origin to Hong Kong when it renews.** That would remove the
cross-border leg from the path entirely: Sydney would connect at roughly 140 ms direct, and
domestic players would take about +15 ms.

*Decision signal:* `ping <ORIGIN_IP>` during weekend peak. If the cross-border leg starts
losing packets under load, even the private backbone cannot be relied on and the move is
worth it. If it stays clean, the current split stands.

*If moving:* the Hong Kong region has no managed game-server panel, so it would be a
SteamCMD install with the origin's `Saved` directory copied across.
