---
title: "Projects"
---

## Thingmill

{{< figure class="avatar" src="/images/thingmill_logo.png" alt="logo thingmill">}}

Non-profit engineering collective founded in 2018, run by two engineers: [Matthieu Bessat](https://matthieubessat.fr/fr/) and myself. We take technical projects end to end, from design to commissioning. Revenue from client work funds the tools we provide to associations for free.

**Electronics & instrumentation** - from schematic to assembled board, up to the bench that qualifies it.

- Analog electronics, and some digital
- Schematics and PCB layout, prototypes, debugging, small series
- Test and measurement benches
- Interfacing legacy instruments with a PC

**Technical software** - the software that drives the hardware and makes its data usable.

- Data acquisition from sensors and instruments
- Plots and measurement reports, test automation
- Web, desktop and embedded applications

**Digital tools for associations** - hosted and maintained by us, free of charge.

- Websites and apps: members, publications, ticketing
- Open-source software, backups and maintenance included
- [PageAssos](https://pagesassos.thingmill.fr/): online directory of a town's associations

**Infrastructure** - self-hosted platform running all Thingmill services, also used as my test environment.

- Proxmox VE on a Dell PowerEdge R710, TrueNAS storage
- OPNsense firewall, segmented VLANs
- Monitoring and alerting with Prometheus, Grafana and Alertmanager
- Local and off-site backups
- FTTH 1 Gb uplink, Eaton 5130 UPS

[thingmill.fr](https://thingmill.fr) · [status.thingmill.fr](https://status.thingmill.fr)

<div class="tags">
  <span class="tag">PCB design</span>
  <span class="tag">instrumentation</span>
  <span class="tag">associations</span>
  <span class="tag">Proxmox</span>
  <span class="tag">sysadmin</span>
  <span class="tag">open-source</span>
</div>

---

## DLR-Audio

{{< figure class="avatar" src="/images/dlr_audio.png" alt="logo dlr-audio">}}

Technical documentation platform for Hi-Fi equipment, started in 2023: design analyses, restoration reports, measurements and model histories, focused on active and passive gear that is poorly documented online.

- Loudspeaker driver measurements: Thiele/Small parameters (LIMP/ARTA, in-house measurement jig), shared method page
- Restoration and alignment guides, e.g. Philips MFB active speakers
- Sound recording: live orchestra recordings with a spaced AB pair of B&K omnidirectional measurement microphones

Companion to [docs.stoneset.fr](https://docs.stoneset.fr/ELECTRICAL_AUDIO/) which archives technical documentation for audio equipment.

[dlr-audio.com](https://dlr-audio.com)

<div class="tags">
  <span class="tag">acoustics</span>
  <span class="tag">Hi-Fi</span>
  <span class="tag">T/S parameters</span>
  <span class="tag">sound recording</span>
  <span class="tag">metrology</span>
</div>

---

## Hi-Fi restoration

Restoring vintage Hi-Fi equipment of all kinds: buying broken gear, diagnosing, repairing and bringing it back to spec. Building a personal audio system incrementally. Also doing acoustic analysis work: frequency response measurements of drivers, custom crossover filter design for loudspeakers.

<div class="tags">
  <span class="tag">analog electronics</span>
  <span class="tag">Hi-Fi</span>
  <span class="tag">acoustics</span>
  <span class="tag">repair</span>
</div>

---

## Archive

*Past projects, no longer maintained.*

### RetroBox *(2018 - 2022)*

{{< figure class="avatar" src="/images/retrobox.png" alt="console">}}

Open-source handheld gaming console built around a Raspberry Pi Zero W running RetroPie with a custom OS layer, able to emulate games up to the PS1. I designed the PCB from scratch in Autodesk Eagle - schematic, custom component libraries, I/O placement. The board went through several prototypes before reaching the final version.

- 6h battery life
- Color display, HDMI output
- Wi-Fi and Bluetooth (headset, controller)
- Fully documented assembly process aimed at learning electronics hands-on

[github.com/RetroBox](https://github.com/RetroBox) · [retrobox.tech (archived)](https://web.archive.org/web/20250223103818/https://retrobox.tech/en/)

<div class="tags">
  <span class="tag">Eagle PCB</span>
  <span class="tag">embedded</span>
  <span class="tag">Raspberry Pi</span>
  <span class="tag">open-source</span>
</div>
