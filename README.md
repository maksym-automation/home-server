# Home server: smart home, monitoring and backups

**English** · [Українська](README.uk.md)

My own home server, which I run the way I would run a small client's infrastructure. The configuration lives in git,
nothing is exposed to the internet, backups get verified, and in the morning a dashboard shows what changed overnight.

In Ukraine a home server first of all has to survive power outages. This one knows whether the grid is up
and how long the backup battery will last. It switches off heavy loads and warns me about scheduled outages.

> The configuration contains addresses and keys, so the working repository is private. This page describes how it is built.

![HQ: the hardware of the house as a live 3D scene](docs/screens/hq-overview.png)

*All screenshots on this page use demo data. Device brands and the home security equipment are left out of the screenshots.*

## What runs on it

- **Home Assistant** (lights, climate, boiler, sockets, sensors) with Zigbee2MQTT and a Mosquitto broker.
- **HQ**, my own dashboard for the server, its services and security (screenshot above).
- **Bills**, a household billing app, and two small websites published through Cloudflare Tunnel.
- Monitoring and container management; a NAS for backups.

Everything runs in Docker on a small Linux box. A wall-mounted tablet serves as the home control panel.

## The flat as a live 3D plan

One of the Home Assistant screens is a 3D model of the flat. Lights, temperatures and power draw are live states, and each kind of data is a layer that can be switched on or off: rooms, lights, climate, plants, devices, energy, automation.

![3D plan of the flat with climate and energy layers](docs/screens/flat-3d.png)

*The interface is in Ukrainian; for these screenshots it is translated into English, the plan is mirrored and the data is made up.*

**Tap a device to see its rules.** The panel shows the power draw, today's hours and the automations behind the device, each with its own switch.
Here the water heater is off, and the panel says why: it is waiting for the washer.

![Water heater panel with its automations](docs/screens/flat-rule.png)

On a phone the plan stands upright, and the device panel slides up from the bottom.

<p>
  <img src="docs/screens/flat-phone.png" alt="3D plan on a phone with the climate layer" width="300">
  <img src="docs/screens/flat-phone-rule.png" alt="Water heater panel on a phone" width="300">
</p>

### Planning around outages

The Energy page puts the outage schedule next to what is running now. It answers practical questions: will the wash finish before the power goes off, how long will the battery last, which sockets keep working.

![Energy page: outage schedule, battery forecast, what fits before the outage](docs/screens/energy-planner.png)

The same rules work without anyone looking at the screen:

- The power goes off: the water heater is switched off and stays off. When the power returns, it goes back to its previous state.
- The washer starts: the water heater pauses, then resumes when the wash is done.
- If I do need hot water during an outage, a button in the phone notification overrides the rule until the power is back.

## Configuration as code

- 25 Home Assistant packages, more than 60 automations and 16 custom Lovelace cards (JavaScript), all in git.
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

## HQ: the dashboard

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

### The house as a 3D scene

The overview is a model of the real setup: batteries, router, server, NAS, laptop and phone, connected the way they are at home. Cables show where power and data flow, and each label shows the current state.
Choosing a section moves the camera to the device it is about.

**Inside the server.** The lid lifts, and every container is a block. The taller the block, the more memory it uses.

![Containers inside the server](docs/screens/hq-server.png)

**Power outage.** The scene shows what is still running and on which battery. The state can be previewed at any time, without waiting for a real outage.

![Power outage view](docs/screens/hq-outage.png)

On a phone the scene and the list scroll together. If the browser has no WebGL, the same data is shown as plain lists.

<img src="docs/screens/hq-phone.png" alt="HQ on a phone" width="300">

The scene is written with three.js: the models are built in code from the real dimensions, with no downloaded assets. A few are scaled so that everything fits one frame.

## Dashboards: one design system for the whole house

The wall tablet and the phones run Home Assistant dashboards. Before redesigning a single screen I wrote the style down: named tokens, colors with exactly one meaning each, a type scale, radii and spacing, and rules for charts.

![Design tokens](docs/design/design-tokens.png)

Seven components are built from these tokens. Every new dashboard or integration is assembled from them.

![Components](docs/design/components.png)

Every card starts as several variants, and only one goes into Home Assistant.
For example, the energy card on the home screen: the old one repeated the Energy page, so three directions were compared, and "what is happening now" won.

![Energy card variants](docs/design/energy-card-variants.png)

The air quality card was tried in four forms; the plain scale was chosen.

![Air quality card variants](docs/design/air-card-variants.png)

This is the first Energy page built only from these components. The outage planner shown above has since replaced it.

![Energy dashboard](docs/design/energy-dashboard.png)

## How I work on it

- A single roadmap of open items, a change log, and a `solutions/` folder with one file per solved problem.
- Irreversible actions (schema migrations, recreating containers, firewall changes) wait until there is a written plan with a rollback.
- Before a Home Assistant upgrade I write a rollback plan, and afterwards I check every dashboard.

## Stack

Linux · Docker · Home Assistant · Zigbee2MQTT · MQTT · Python · SQLite · JavaScript · three.js · Cloudflare Tunnel · rclone · NAS
