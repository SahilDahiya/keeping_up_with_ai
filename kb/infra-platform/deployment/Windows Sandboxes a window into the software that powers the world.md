---
title: 'Windows Sandboxes: a window into the software that powers the world'
kind: blog
topic: infra-platform
subtopic: deployment
secondary_topics:
- agents/computer-use
summary: 'Modal launched Windows Sandboxes in public beta: isolated Windows Server
  2025 microVMs on the same Sandbox API as Linux, with a headless 1920x1080 desktop
  for GUI/Computer Use, autoscaling to hundreds of thousands of concurrent instances,
  Memory Snapshots for fast fan-out of pre-configured images, and per-second CPU/memory
  billing with a 1.5x licensing multiplier.'
triage: null
skip_reason: null
source: modal
url: https://modal.com/blog/windows-sandboxes-available-beta
author: Olivia Johnston; Connor Adams
published: '2026-12-14'
fetched: '2026-12-15T06:08:22Z'
classifier: claude
taxonomy_rev: 2
words: 875
content_sha256: aa8cbcb20eca965979e776e86003b4768bdf0e23ff5e9daeabbd869812be2a88
---

# Windows Sandboxes: a window into the software that powers the world

[Windows Sandboxes](https://modal.com/docs/guide/sandbox-windows) are isolated, fully licensed Windows Server 2025 microVMs with the same Sandbox API you already use for Linux. They’re now available to anyone in public beta.

Windows Sandboxes support the core features that make Modal Sandboxes great to work with like high concurrency, fast cold starts, and elastic resourcing. With them, your PowerShell and .NET code will work, you can build and test Windows apps, and Computer Use works out of the gate.

Normally, running Windows in the cloud means provisioning fixed-size VMs, waiting minutes to boot, and paying for idle cores and licenses around the clock. Windows Sandboxes on Modal behave more like serverless infrastructure: fast to fan out, cheap when idle, and easy to isolate.

```
import modal
app = modal.App.lookup("windows-sandbox", create_if_missing=True)
image = modal.Image.from_name("modal/base/windows-server:latest")
sb = modal.Sandbox.create(app=app, image=image, memory=8192)
try:
    p = sb.exec("cmd", "/c", "ver")
    print(p.stdout.read()) # Microsoft Windows [Version 10.0.26100]
    p = sb.exec("cmd", "/c", "whoami")
    print(p.stdout.read()) # modalwin\administrator
finally:
    sb.terminate()
```
## Why Windows, why now

There’s exactly one engineer on the Modal team who regularly works on Windows, and a few more who dabble in it for PC gaming here and there. Across AI-native companies, there’s nothing unusual about that.

iOS leads the market for AI-obsessed software engineers, and Linux has the market for their agents, but most of the world runs on Windows. Around 71% of the world’s desktops run Windows (20% macOS). There are 1.4 billion monthly active Windows devices. Your doctors and nurses use Windows PowerChart. Your mortgage runs on Windows. The Excel models behind billion-dollar transactions were all built on Windows.

Inside a Linux sandbox, coding agents can do a whole host of OS-agnostic tasks: working on code that runs on Linux servers in production (e.g., a lot of it), making API calls, reading files, generating websites, and on. Essentially anything that engineers were doing in the SaaS / web 2.0 era of software can be accomplished from within a Linux machine.

But if agents are going to do more than create websites and SaaS apps, they need to be able to build and use the apps that run most enterprises today. They need a Windows desktop, Computer Use that works, and they’d best learn Excel macros and Ctrl+Alt+Del.

## microVM Isolation

Every Windows Sandbox runs inside its own Cloud Hypervisor microVM on native KVM, with no shared kernel with the host or other tenants. Each Windows Sandbox boots with a pre-configured `1920x1080` headless desktop so GUI apps, screenshots, mouse/keyboard automation, and Windows UI Automation work out of the box via `exec()`.

Windows Sandboxes are fully integrated into the broader Modal cloud ecosystem, so the Volumes, Cloud Bucket Mounts, Secrets, Tunnels, Connect Tokens, and Outbound Policies you’ve already set up work out of the box.

## Scaling to hundreds of thousands of concurrent Sandboxes

Windows Sandboxes run on the autoscaling microVM infrastructure that also powers our Linux Sandboxes, so they’re capable of scaling to hundreds of thousands of concurrent Windows desktops.

Whether you're running massive computer-use RL rollouts, sweeping thousands of eval trajectories, or fanning out parallel .NET and Win32 test suites, you can burst from zero to massive concurrency on demand and tear every VM down the second it finishes.

## Instant fan-out with Memory Snapshots

Most Windows workloads like computer-use agents, desktop automation, and evals need GUI apps, SDKs, or enterprise software installed before an agent can do anything useful. Running those installers takes time, and re-running them on every Sandbox start would be painful. Custom images let you set up once, reuse often, and start up fast.

![](https://modal-cdn.com/marketing/images/02-split-guide-4k.webp)

To customize an environment:

- Boot a Sandbox from the default Windows image.
- Install what you need with `sandbox.exec()`: apps, SDKs, whatever your agent will use.
- Snapshot the filesystem and save it as a [named image](https://modal.com/docs/guide/named-images#starting-sandboxes-using-named-images).

Disk blocks stream lazily on demand across the 512 GiB root disk, so even multi-gigabyte desktop apps stay fast to boot when loading.

## Resources and pricing

Agent and computer-use workloads have extreme peak-to-average CPU ratios: a sandbox spikes hard while launching an app like Power BI, compiling, or rendering charts, then sits nearly idle while waiting on LLM tokens or human input.

Modal Windows Sandboxes use the same [CPU bursting and active-usage billing](https://modal.com/blog/sandbox-bursting) as Linux Sandboxes. We recommend:

- Setting no CPU resource request. Your Sandbox will automatically “burst” to consume more cores when needed
- You're billed per second on `max(request, actual)` CPU. Pay for the resources you’re using, and pay almost nothing when idle

Licensing costs are per-CPU, and to support them we have a 1.5x multiplier on the regular CPU list price for Sandboxes.

Memory bursting is not currently supported on Windows Sandboxes. Request memory resources for your expected peak usage. Memory is priced the same as Linux.

| Resource | Per second | Per hour | 
|---|---|---|
| CPU | $0.00005913 / CPU / s | $0.2129 / CPU / hr | 
| Memory | $0.00000667 / GiB / s | $0.0240 / GiB / hr | 

## Try Windows Sandboxes today

Windows Sandboxes are available to all Modal users. They’re currently in beta, and you can find a [full feature matrix and list of known limitations in our docs](https://modal.com/docs/guide/sandbox-windows).

Try them today, and let us know what you think!
