# Home server: smart home, monitoring and backups

**English** · [Українська](README.uk.md)

My own home server, which I run the way I would run a small client's infrastructure: configuration in git, backups that get checked, and one dashboard that shows whether anything needs attention.
In Ukraine it also has to live with power outages, so it knows whether the grid is up and how much battery is left.

> The working repository is private: it contains addresses and keys. Screenshots use demo data.

![HQ: the hardware of the house as a live 3D scene](docs/screens/hq-overview.png)

## The flat as a live 3D plan

A Home Assistant screen with a 3D model of the flat. Lights, climate, plants and energy are layers that can be switched on and off. Tap a device to see its power use and the automations behind it.

![3D plan of the flat with climate and energy layers](docs/screens/flat-3d.png)

<p>
  <img src="docs/screens/flat-phone.png" alt="3D plan on a phone with the climate layer" width="300">
  <img src="docs/screens/flat-phone-rule.png" alt="Water heater panel on a phone" width="300">
</p>

*The interface is in Ukrainian; for these screenshots it is translated into English and the plan is mirrored.*

## Power outages

- The power goes off: the water heater switches off, and returns to its previous state when the power is back.
- The washer starts: the water heater waits until the wash is done.
- Hot water needed anyway: one button in the phone notification overrides the rule.

![Energy page with the outage schedule](docs/screens/energy-planner.png)

## HQ: the server dashboard

A 3D model of the real setup: power, network, server, NAS. Open the server and every container is a block; switch to the outage view and see what keeps running and on which battery.
A nightly audit compares ports, containers and keys with an approved state and flags anything I did not change myself.

![Containers inside the server](docs/screens/hq-server.png)

![Power outage view](docs/screens/hq-outage.png)

## Security and backups

- Nothing is reachable directly from the internet: remote admin goes over a private VPN, public sites through an outbound tunnel.
- Regular copies go to a NAS and, encrypted, to the cloud. I have test-restored them using my own written guide.

## Stack

Linux · Docker · Home Assistant · Zigbee2MQTT · MQTT · Python · SQLite · JavaScript · three.js · Cloudflare Tunnel
