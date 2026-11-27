# Home server: smart home, monitoring and backups

My own home server, which I run the way I would run a small client's infrastructure. The configuration lives in git,
nothing is exposed to the internet, backups get verified, and in the morning a dashboard shows what changed overnight.

In Ukraine a home server first of all has to survive power outages. This one knows whether the grid is up
and how long the backup battery will last. It switches off heavy loads and warns me about scheduled outages.

> The configuration contains addresses and keys, so the working repository is private. This page describes how it is built.

![Pulse server dashboard](docs/screens/pulse-overview.png)

## What runs on it

- **Home Assistant** (lights, climate, boiler, sockets, sensors, camera) with Zigbee2MQTT and a Mosquitto broker.
- **Pulse**, my own dashboard for the server and its security (screenshot above).
- **Bills**, a household billing app, and two small websites published through Cloudflare Tunnel.
- Monitoring and container management; a NAS for backups.

Everything runs in Docker on a small Linux box. A wall-mounted tablet serves as the home control panel.

## Configuration as code

- 21 Home Assistant packages, 27 automations, 6 dashboards and 12 custom Lovelace cards (JavaScript), all in git.
- A small design system for the dashboards: colour tokens, semantic colours, spacing, typography, 44 px touch targets.
  Each dashboard is checked on a tablet and on a 390 px phone screen before it is considered done.
- Scripts that deploy dashboards and reload configuration through the Home Assistant WebSocket API, without clicking through the UI.
- New automations and notifications are added switched off. I turn each one on by hand.

## Security

- **No open inbound ports.** Admin access only over a private VPN; public sites only through an outbound tunnel.
- **Sites are isolated from the home network** at the firewall level; the rules are restored automatically after a reboot.
- Docker bypasses the host firewall when it publishes ports, so every third-party compose file is bound to the local interface through an override. I learned this the hard way and wrote it down.
- MQTT without anonymous access, SSH by key only, the dashboard runs in a read-only container without extra capabilities.

## Backups and recovery

- 3-2-1: weekly copies to the NAS plus a cloud copy encrypted with my own key. Secrets go into a separate encrypted archive.
- There is a step-by-step restore guide, and I've tested it twice from scratch. Checksums matched and the restored configuration passed validation.
- If the cloud upload fails, the next run catches up automatically.

## Pulse: the dashboard

One page that answers three questions: *Is everything safe? Is there anything I need to do? What changed?*

```mermaid
flowchart LR
  C[collector<br/>every minute] --> DB[(SQLite)]
  A[nightly audit<br/>vs. baseline] --> DB
  G[dashboard guard<br/>every 15 min] --> DB
  DB --> W[read-only web UI]
  DB --> HA[Home Assistant] --> P[phone notifications]
```

- The collector pulls SSH logins, firewall blocks, container state, backups, power, OS updates, domain and TLS expiry dates.
- Every night an audit takes a snapshot of the security posture (ports, containers, tunnel, VPN, SSH keys, cron, isolation)
  and compares it with an approved baseline. A deliberate change is accepted with one command; anything else is flagged.
- During an internet outage checks are marked *not verified* instead of raising false alarms.
- Plain Python with no third-party dependencies, SQLite and a read-only web UI.

The next version of the UI is still in design. I drew several directions using one real day from the database. Two of them:

**Time machine.** The whole day on one axis: every event is a spike on the "heartbeat" line, and below it are tracks for power, backup line, internet, server, Home Assistant and the website. Drag the time or tap an event, and the page shows the state of the house at that minute together with the chain of causes.

![Pulse: time machine](docs/design/pulse-time-machine.png)

**Dark cockpit**, the idea taken from aircraft panels. 24 lamps: a dark lamp means everything is fine, and only what needs attention lights up.

![Pulse: dark cockpit](docs/design/pulse-cockpit.png)

## Dashboards: one design system for the whole house

The wall tablet and the phones run Home Assistant dashboards. Before redesigning a single screen I wrote the style down: named tokens, colors with exactly one meaning each, a type scale, radii and spacing, and rules for charts.

![Design tokens](docs/design/design-tokens.png)

Seven components are built from these tokens. Every new dashboard or integration is assembled from them.

![Components](docs/design/components.png)

Every card starts as several variants drawn on real data from the house, and only one goes into Home Assistant.
For example, the energy card on the home screen: the old one repeated the Energy page, so three directions were compared, and "what is happening now" won.

![Energy card variants](docs/design/energy-card-variants.png)

The air quality card was tried in four forms on a day of real sensor data; the plain scale was chosen.

![Air quality card variants](docs/design/air-card-variants.png)

Here is the Energy page on the wall tablet, built only from these components.

![Energy dashboard](docs/design/energy-dashboard.png)

## How I work on it

- A single roadmap of open items, a change log, and a `solutions/` folder with one file per solved problem.
- Irreversible actions (schema migrations, recreating containers, firewall changes) wait until there is a written plan with a rollback.
- Before a Home Assistant upgrade I write a rollback plan, and afterwards I check every dashboard.

## Stack

Linux · Docker · Home Assistant · Zigbee2MQTT · MQTT · Python · SQLite · JavaScript · Cloudflare Tunnel · rclone · NAS
