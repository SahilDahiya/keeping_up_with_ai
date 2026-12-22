---
title: How we secure sandbox network traffic
kind: blog
topic: product-engineering
subtopic: security
secondary_topics:
- agents/harness
summary: Baseten explains how it isolates agent sandboxes with Carbon microVMs (separate
  guest kernels per sandbox) and enforces per-sandbox firewall rules via VPP (Vector
  Packet Processing) instead of the host kernel, plus Prism, their internal traffic-monitoring
  tool for detecting anomalous sandbox network activity.
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/how-we-secure-sandbox-network-traffic/
author: Mathis Joffre; Jonathan Kunder; Chloe Florit
published: '2026-12-21'
fetched: '2026-12-22T06:06:33Z'
classifier: claude
taxonomy_rev: 2
words: 868
content_sha256: ee55736640403b28dc18a7b5e8a5205b42cdbbf87dbe0122344f091595d4b43f
---

# How we secure sandbox network traffic

# How we secure sandbox network traffic

Learn how we secure sandbox networking with microVMs, firewall rules, and Prism, our traffic monitoring tool.

- Authors
- Published

![Sandbox network traffic banner](https://www.datocms-assets.com/104802/1797870272-image-2.png?auto=format&w=1600)

Inside a sandbox, an agent might call APIs, install packages, or connect to databases and other sandboxes. Each one of those actions sends traffic over the network, and that traffic is processed by networking software on the host server.

If that software has a bug, malicious code in a sandbox could send specially crafted packets to exploit the bug and reach other sandboxes, customers, or the host server. And even without a bug, malicious code can use the network to send data from the sandbox to a server the attacker controls.

In this post, we’ll explain how we protect against both risks with sandbox isolation and Prism, our internal tool for monitoring sandbox traffic.

## Securing sandboxes inside and out

We protect sandboxes in two ways: we isolate each sandbox, and we control which traffic can go in and out.

### Isolating each sandbox in a microVM

On Baseten, each sandbox runs in its own [Carbon](https://blaxel.ai/blog/introducing-carbon) microVM. MicroVMs are more secure than Docker containers because each microVM has its own guest kernel. Code running in a Docker container relies on the host kernel, so a vulnerability in the host kernel could let an attacker access anything on the host, including other sandboxes.

### Controlling sandbox traffic with firewall rules

Each sandbox also has a [firewall configuration](https://docs.blaxel.ai/Sandboxes/Proxy-domains) that controls which traffic is allowed in and out. You can allow or block specific domains (e.g., `github.com`). Firewall rules can also be more precise. For example, a rule can let an agent download files from Google Cloud Storage but block it from uploading files there. These are just a few of the rules you can set.

Firewall rules are configured outside the sandbox, so an agent running inside it can't change them.

## How VPP protects the host server

We use VPP (Vector Packet Processing), open-source networking software, to handle network traffic on the host and enforce firewall rules programmed for each sandbox.

Without VPP, network traffic is handled by the host kernel instead. The kernel is the main part of the server’s operating system, usually Linux. It controls what a program can access (e.g., files, memory, network). So a bug in the kernel’s networking code could give an attacker control of the host.

We don’t send sandbox traffic through the host kernel. Instead, we send it through VPP, which runs outside the host kernel. If a packet exploits a bug in VPP, the attacker gets control of that one program. The kernel only allows VPP to handle network traffic, so a compromised VPP can’t automatically read other programs’ memory or take over the host.

## How we monitor sandbox activity

Prism is our internal network monitoring tool, which helps us detect and investigate unusual network activity. Prism shows us which sandbox opened a connection, its destination and timing, and how much traffic was sent. This helps us keep sandboxes secure and the network healthy.

We built Prism to monitor sandbox traffic across all compute providers we use. Network monitoring tools are usually tied to a single cloud and produce raw logs, so teams need separate tools to analyze and visualize the data. But with Prism, we control the whole stack (storage, analysis, and visualization).

### How Prism collects traffic data

Because traffic is encrypted, Prism does not see the content of packets. Recording every packet would slow our servers down, so Prism uses sFlow, which defines how servers should sample their network traffic and report it. With sFlow:

- On each server, VPP picks a random sample of packets and sends each packet’s header to Prism.
- The header shows where the packet came from and where it was going. Encryption does not hide a packet's header, so Prism can tell which sandbox opened a connection, where it went, and when.
- sFlow samples a fixed share of packets. Scaling the samples by that rate gives a good estimate of how much traffic each sandbox sent. If a sandbox sends large amounts of data to an unknown server, we can investigate whether an attacker is stealing data from that sandbox.

### Investigating security incidents

Many sandboxes run on the same server, so a security alert about a server doesn't tell us which sandbox is involved. For example, say a security alert flags traffic from one of our servers to a suspicious IP address. Prism shows us which sandbox opened the connection, so we can investigate that sandbox.

## Defending sandboxes against untrusted code

Agents run code that no one has reviewed, and attackers know it. Isolating sandbox traffic with VPP, monitoring it with Prism, isolating each sandbox in a microVM, and offering scoped, time-limited access tokens are just some of the ways we limit the impact of malicious activity and trace it back to its source.

If you want a deeper dive into how we protect customer workloads, read about [our approach to agent-speed attacks](https://www.baseten.co/blog/improved-controls-for-the-new-era-of-cyberattacks/) and [how we secure our inference clusters](https://www.baseten.co/blog/how-we-secure-100-clusters-across-20-clouds/), or explore our other [security blogs](https://www.baseten.co/blog/category/security). To discuss any of these topics with our engineers, [reach out](https://www.baseten.co/talk-to-us/)!
