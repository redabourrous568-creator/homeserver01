# homeserver01

Complete documentation, Docker Compose configs, and terminal commands for my self-hosted Debian 13 home server running Immich, Navidrome, and Tailscale on 4 GB RAM.

## Overview

Today, I decided to build a personal home server to connect all my devices without relying on third-party cloud subscriptions. My primary goal is to have a reliable storage solution for my files where I control the hardware and data, while keeping everything lightweight, low-power, and self-contained on a single machine.

To kick off the project, I'm using an old laptop as a testbed. With 4 GB of RAM, running heavy storage appliances out of the box didn't make sense, so I went with a minimal Linux setup running lightweight Docker containers instead. I have a 500 GB SSD partition mounted at `/mnt/ssd` (with ~411 GB free) for media storage, and I use Tailscale so I can reach the server securely over mobile data without opening ports on my router.

Before scaling up the hardware, I'm considering buying a 3D printer. It would open up new possibilities and allow me to learn through rapid prototyping—especially for printing custom front plates, brackets, and modular 10-inch server rack parts as this laptop setup eventually evolves into a proper mini rack.

## Operating System

I started by looking for the right operating system: one that uses the least amount of RAM while staying future-proof, with a large community I can rely on for help. The right OS for my use case was headless Debian 13 (Trixie), which I flashed onto the laptop using Rufus. Because it runs completely in the terminal with no desktop environment, it sits around 150–300 MB of RAM at idle, leaving almost all of the 4 GB free for containers. On the first day, I started over Wi-Fi without extra adapters or external drive bays, and that didn't stop me from getting the system online.

## Services

* [Navidrome](https://github.com/navidrome/navidrome) — Self-hosted music streaming
* [Immich](https://github.com/immich-app/immich) - Self-hosted photo and video backup