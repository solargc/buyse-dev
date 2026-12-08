+++
title = "cosmotron"
date = 2026-10-01

[extra]
thumbnail = "thumbnail.jpg"
+++


After deploying [bahut](/projects/bahut) on a VPS, I wanted to go further with infrastructure and automation. I found online an abandonned second hand server looking for a new home.

<img src="thumbnail.jpg" alt="cosmotron" class="show crop">


**Lenovo ThinkCentre M75q Tiny**

AMD Ryzen, 16 GB of RAM, a 512 GB NVMe drive: small, quiet and cheap. For the initial tests, I connected the machine to my router over Ethernet, used an HDMI capture card to my laptop and booted from a NixOS minimal USB stick.

- [SMART](https://www.smartmontools.org/) on the NVMe: healthy, 0% wear despite its age.
- [stress-ng](https://github.com/ColinIanKing/stress-ng) on all 12 threads for 10 minutes: no crashes.
- [memtest86+](https://memtest.org/) for a few passes: no errors.

Perfect, welcome home.


**NixOS, again.**

I read on /r/homelab and /r/selfhosting that people were happy with Proxmox, but given how smooth the NixOS installation had gone on the VPS I couldn't see myself using anything else.

The server is installed from my laptop. A flake defines the entire system configuration [nixos-anywhere](https://github.com/nix-community/nixos-anywhere) + [disko](https://github.com/nix-community/disko) partition the disk and install the system over SSH. The disk layout itself is just another file in the repo.


**Infrastructure design**

The declarative nature of NixOS makes running directly on the host very easy and probably enough for my needs, but I wanted to experiment a bit with VMs to introduce some isolation. I chose ZFS which allows to enforce storage quotas with one pool split into datasets.

<img src="diagram.png" alt="diagram" class="show full">

The server runs two small VMs with [microvm.nix](https://github.com/microvm-nix/microvm.nix):

- cosmotron: a playground for monitoring tools and experiments
- telechou: household apps, starting with **Immich** for photos.

Each VM is just another NixOS configuration in the same repo. They share the host's Nix store read-only, so they boot in seconds and take almost no disk space. Their root filesystem lives in RAM and is rebuilt at every start; only <code style="white-space: nowrap;">/var</code> persists.


**Monitoring**

The first job for cosmotron is to monitor the infrastructure. I went with the classic Prometheus and Grafana stack, with each component having a specific role:

- [node_exporter](https://github.com/prometheus/node_exporter) exposes system metrics (CPU, RAM, disk, network) on the host and both VMs.
- [Prometheus](https://github.com/prometheus/prometheus) scrapes those metrics every 15 seconds and stores them as time series.
- [Grafana](https://github.com/grafana/grafana) queries Prometheus to build dashboards.

<img src="monitoring.jpg" alt="monitoring" class="show half">


**What's next**

The infrastructure is up and running, but a few things are still missing: backups using ZFS snapshots and an external drive, a couple of alerts, and HTTPS with a proper domain name.

The entire Nix configuration is available [here](https://github.com/solargc/nixos-homelab).

*A note on the workflow: Claude was used to explore architectural choices, generate configuration and troubleshoot along the way.*
