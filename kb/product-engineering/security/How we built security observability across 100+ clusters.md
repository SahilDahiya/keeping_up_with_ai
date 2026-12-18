---
title: How we built security observability across 100+ clusters
kind: blog
topic: product-engineering
subtopic: security
secondary_topics:
- evals-observability/monitoring
summary: 'Describes how Baseten built security observability across 100+ clusters
  on 20+ clouds: unifying Kubernetes audit, host, DNS, SSH, and access logs into one
  queryable system, redacting sensitive data at the source, using WORM-protected off-source
  log exports to resist tampering, and routing alerts through an AI investigator for
  triage.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/how-we-built-security-observability-across-100-clusters/
author: Animesh Dwivedi
published: '2026-12-16'
fetched: '2026-12-18T06:06:06Z'
classifier: claude
taxonomy_rev: 2
words: 1581
content_sha256: 77b4654d75ce8231ea532e61157ca33147c2fdaf29c29eb0b8e3f78891ec6473
---

# How we built security observability across 100+ clusters

Security
# How we built security observability across 100+ clusters

How we log, centralize, protect, and test security telemetry across 100+ clusters on 20+ clouds, plus a checklist for auditing your own stack.


- Authors
- Published

With a security landscape where attacks happen within minutes, it’s essential to detect and act on incidents at least as quickly. Most observability systems are built for reliability: detecting whether a service is up, how fast it is, and if there are any bottlenecks. But security observability needs to answer different questions: who took an action, with what credentials, what they tried to act on, and whether it worked.

Logs make that possible. But detections only work if your logs capture the right activity, reach investigators, and can't be tampered with. We've built our observability systems to detect and respond to security incidents in real time, including attacks that target the logs themselves. This post covers how we accomplish that across [our fleet of 100+ clusters](https://www.baseten.co/blog/how-we-secure-100-clusters-across-20-clouds/), including a checklist that summarizes how we design security observability. Use it to audit your own setup or assess another provider’s.

To build a comprehensive observability system for security, we worked backward from the four questions a responder asks during an incident:

| Question | Requirements | 
|---|---|
| Who acted? | Request and administrative records carry the identity and the credential behind each action. | 
| What did they touch? | Access records cover application activity and sensitive data paths, including model weight distribution. | 
| What changed in the infrastructure? | Kubernetes audit, host, DNS, and SSH logs give infrastructure context across the fleet. | 
| Does the activity fit an expected pattern? | Records from every layer go to one system, where they can be queried together. | 

The next decision is what to leave out: more detail makes logs more sensitive without always making them more useful. Our exclusion principles are:

- **Activity without content:** Our inference activity summaries record request metadata: who called what, from where, how often, and with what result. We never store model inputs or outputs (see our [blog on ZDR](https://www.baseten.co/blog/audited-zero-data-retention-for-inference/) for more details on how we handle data).
- **Redaction at the source:** We redact sensitive query-parameter values from application access logs at the source, so they never reach downstream storage or tools.
- **Audit records without bodies:** For selected Kubernetes audit sources, we retain investigation metadata while removing full request and response bodies before export.

From there, we apply this across our entire fleet: 20+ clouds and 100+ clusters.

We treat compute as fungible, so workloads can run on any cluster in our fleet. We partner with over 20 cloud providers to meet our customers' demand, and we hold them all to the same security-logging standard. Provider defaults vary, so that often means adding our own collection policies.

Attacks usually cross layers: a key is used at the edge (the network boundary where outside traffic enters), something changes in a cluster, and data moves. An event that looks ordinary in isolation can become significant next to activity elsewhere. That's why we ship logs from every layer and provider to one central system. With everything in one place, we can:

- **Trace credential activity:** Access records show how a credential was used and separate successful actions from denied attempts.
- **Spot unexpected data access:** Audit records on data paths let us compare observed activity with the flows the platform is designed to produce.
- **Triage alerts automatically:** Our AI investigator reviews security alerts, assigns a priority, and pages an on-call responder for critical issues.

Because logging agents run on every cluster and report to a central system, the pipeline itself is a useful target for attackers. In response, we also protect against actions an attacker might take against our logging pipeline.

(More details on how we counter each action below the table.)

| Attacker action | Control that counters it | 
|---|---|
| Operate where nothing is recorded | Targeted coverage beyond cloud provider defaults. | 
| Erase the record | Off-source log exports and WORM protection for stored log versions during their configured retention period. | 
| Read the logs to learn about our systems or customers | Write-only ingestion credentials, read access controlled by log source, and limits on what is logged. | 
| Pivot through the pipeline | Narrowly scoped credentials and restricted network access to telemetry endpoints. | 
| Act quickly | Low-latency log ingestion pipelines, automated detection. | 

If most clusters have strong logging and a few have weak logging, an attacker can work from the weak ones. We operate on a model where coverage is defined by what an investigation needs, not by what a provider offers by default.

Because a configured collector alone doesn't establish that usable evidence reaches investigators, we include delivery verification and detect unexpected silence as separate parts of validating coverage.

Intruders often clean up after themselves. We export security logs off the systems that produce them, so deleting local logs doesn't erase the exported evidence. We also use [write-once, read-many (WORM) retention](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) to protect stored log versions from alteration or deletion during their configured retention period.

Whether an administrator can bypass that protection depends on the retention mode and permissions. Neither export nor retention makes a compromised source trustworthy. An attacker who controls a machine can still suppress or falsify what it reports from that point on, which is another reason to watch for sources that go quiet.

Logs describe how a system works and who uses it, which makes them worth stealing. Our ingestion controls include scoped, write-only credentials that separate permission to submit records from permission to query them.

Read access to the central store is restricted by log source. We also limit what goes in, as described above, because even redacted logs can reveal who uses a system and how.

Because we want to be prepared for the worst-case scenario, we act on the assumption that a cluster's telemetry credentials will be stolen at some point. Limiting their permissions and lifetime reduces the access available to an attacker.

Log producers get only the permissions that ingestion requires, and network policy limits which workloads can reach telemetry endpoints. For selected audit-log export paths, credentials are short-lived and scoped to a single cluster.

A log-based detection can't evaluate an event until that event reaches it. Collection, buffering, and ingestion delays all consume part of the response window. A pipeline can keep accepting data while detections work from stale records, so availability alone is an incomplete health check.

We treat freshness (the time from an event occurring to its availability for detection) as a security property. Reducing that delay gives responders more time to investigate and contain an attack.

Collecting a log and alerting on it are separate steps, and either can fail silently. So we test selected paths end to end with controlled security tests.

In staging, we have verified selected paths from a controlled event through to a notification for responders. We also use telemetry from controlled production tests to validate detection logic and build regression tests.

Use this to audit your own stack or to evaluate a provider.

- **Questions first:** You have listed the questions an investigation must answer and mapped each to a log.
- **Attribution:** Records carry the actor, credential, target, and outcome. Where you aggregate, you know what attribution you lose.
- **Common standard:** Every environment meets the same coverage requirements, and any differences are known and accepted.
- **Content:** You know which fields an investigation needs, and how sensitive values are removed before export.

- **One destination:** Security logs from every layer can be queried together.
- **Off-source evidence:** Logs are exported off the system that produced them, so deleting local logs does not erase the exported evidence.
- **Retention protection:** You know which log versions are protected by WORM, their configured retention period, and whether the retention mode and permissions allow administrator bypass.
- **Delivery:** Representative events have been checked at the destination, and you know how a missing or delayed source would be detected.
- **Freshness:** You know how long after an event occurs it is available to detections, and how an unexpected delay would be detected.
- **Ingestion permissions:** Permission to submit records is separate from permission to read, alter, or delete them, and you know where it is not.
- **Read access:** Access is controlled by log source, so centralizing records does not grant every reader access to every source.
- **Credential scope:** You know what a stolen ingestion credential can access and how long it stays usable.
- **Network access:** Only workloads that need to send telemetry can reach it.

- **Expected activity:** Expected data flows are defined, and you know which deviations have automated detections.
- **Paging:** Critical alerts reach an on-call responder, and ownership of the response is clear.
- **Validation:** Controlled tests have confirmed that representative security activity produces usable records and the expected alerts.

This work relies on team members across our security, infrastructure, and platform engineering teams. Thank you to everyone who contributed to logging, reviewed changes, and rolled them out across the fleet.

If building this kind of system sounds like your kind of problem, we're hiring. Take a look at our job posting: [Software Engineer, Observability](https://jobs.ashbyhq.com/baseten/3e925ab1-2089-4a79-989e-50479b546eda).

This post is part of our security series. Read the rest in the [security section of our blog](https://www.baseten.co/blog/category/security), and [reach out](https://www.baseten.co/talk-to-us/) if you'd like to go deeper with one of our engineers.
