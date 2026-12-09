---
title: "Homelab"
date: 2026-12-08T16:50:00-06:00
description: "My self-managed infrastructure for hosting applications, automating workflows and learning how systems behave in practice."
tags:
  - Linux
  - Proxmox
  - Docker
  - Networking
  - Self-hosting
status: "Active"
---

# Homelab

## Overview

My homelab is where I run services I actually use and experiment with technologies beyond the browser. It has grown into a small environment built around a three-node Proxmox cluster, Linux virtual machines and containers, centralized storage and Docker applications.

It's not meant to be a miniature enterprise data center. It's a practical place to learn how software behaves after deployment, where networking, storage and recovery matter just as much as writing code.

## Why I built it

I wanted more control over my applications and data, and I wanted to understand what happens between writing a piece of software and keeping it running. Having my own infrastructure lets me try new tools, break things in a controlled environment and learn how to recover from failures.

## Architecture

![Logical homelab architecture: public traffic through Cloudflare Tunnel to selected apps, private access through Tailscale where enabled, two Proxmox nodes hosting workloads, and TrueNAS storage.](homelab-architecture.svg)

The diagram shows the logical architecture, rather than physical placement or network addresses.

| Layer | Technology | Purpose |
| --- | --- | --- |
| Virtualization | Proxmox VE | Run and manage VMs and LXC containers across three nodes. |
| Applications | Debian, Docker, Dokploy | Deploy and operate containerized services. |
| Storage | TrueNAS SCALE, NFS | Keep shared media and application data on centralized storage. |
| Public ingress | Cloudflare Tunnel | Expose only selected HTTP services without opening inbound ports for them. |
| Private access | Tailscale | Private remote access to selected systems. |
| Monitoring | Checkmk (experimental) | Explore infrastructure health checks and monitoring. |

### Services

| Service | What I use it for | Access |
| --- | --- | --- |
| n8n | Workflow automation and API integrations | Restricted |
| PostgreSQL | Application and workflow data | Internal |
| Dokploy | Container deployment and management | Restricted |
| TrueNAS SCALE | Shared storage and datasets | Internal |
| Home Assistant | Home automation | Restricted |
| Grimmory | Self-hosted digital library | Private |
| TubeArchivist | Video archiving | Private |
| File Browser Quantum | File management | Private |
| Tailscale | Remote access | Restricted |
| Checkmk | Monitoring experiments | Private |

<!-- Verify current service inventory and access classifications before publishing. Add only explicitly public, non-administrative URLs. -->

### Public projects and links

- [Personal website](https://page.stellarrounin.com/) — my public blog and portfolio.

These links are public-facing resources; the diagram does not imply that every linked site is hosted in the homelab. Management interfaces and internal endpoints are intentionally not listed.

## What I learned

- Virtualization and containers solve different problems; deciding which to use affects maintenance and isolation.
- DNS and routing failures can look like application bugs. Debugging from the network layer up has saved me time.
- Storage changes need planning. Shared mounts and application volumes have to remain consistent when infrastructure changes.
- A backup is only useful if I can restore it. Separating data from applications makes recovery easier to reason about.
- Exposing a service and making it safe to expose are two different tasks.
