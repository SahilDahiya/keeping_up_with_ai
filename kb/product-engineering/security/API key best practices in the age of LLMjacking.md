---
title: API key best practices in the age of LLMjacking
kind: blog
topic: product-engineering
subtopic: security
secondary_topics: []
summary: 'Explains API key risks from LLMjacking attacks and Baseten''s mitigations:
  team-scoped keys with independent lifecycles, a detectable `b10_` key prefix with
  TruffleHog integration, automatic revocation of leaked/inactive personal keys, and
  workload identity federation (OIDC) as a keyless alternative.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/api-key-best-practices-in-the-age-of-llmjacking/
author: Matt Howard; Nic Slattery
published: '2026-12-10'
fetched: '2026-12-11T06:08:18Z'
classifier: claude
taxonomy_rev: 2
words: 1705
content_sha256: 28cddbffa0f84e52064f4f0693f70e7c62fdec63e599d2e2f7901237ad184db1
---

# API key best practices in the age of LLMjacking

Security
# API key best practices in the age of LLMjacking

Stolen API keys can give attackers paid access to your models. Limit the risk with scoped, rotated keys, or remove it entirely with workload identity.


- Authors
- Published

API keys have long been the primary way to connect applications to models. They’re easy to generate and connect across dev environments, CI/CD pipelines, and production services. But that simplicity also makes them easy to copy into places where they can be exposed, and anyone who obtains a key can exercise the permissions it grants until the key expires or is revoked.

Over the past several months, attackers have increasingly used autonomous agents to find long-lived credentials and gain improper access to systems and platforms, stealing resources, LLM tokens, and more credentials. [Google’s November 2026 AI Threat Tracker](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) describes this proliferation of malicious activity as part of a growing market for stolen access to models. Long-lived inference credentials are now a prime target for attack.

We [recently shared](https://www.baseten.co/blog/improved-controls-for-the-new-era-of-cyberattacks/) how Baseten is adapting its defenses to this threat landscape. API key security is part of that work. We’re making exposed keys easier to detect, limiting how long credentials remain valid, and expanding the ways customers can authenticate without storing a permanent secret. This post explains how those protections work and how to review the credentials your own applications use.

An attacker looking for access can start by scanning public repositories for credentials, a pattern documented in [Google’s LLMjacking investigations](https://cloud.google.com/blog/topics/threat-intelligence/llmjacking-monetizing-compromised-cloud-models). Once they find a working credential, they then test which model services it reaches. Sysdig’s original [LLMjacking](https://www.sysdig.com/blog/llmjacking-evolved-attackers-are-using-stolen-ai-compute-to-build-offensive-agentic-tools) research identified tooling that checked stolen credentials against 10 AI services, along with evidence of a proxy used to access compromised accounts. Reselling that access gives attackers easy income while the victim whose credential was stolen pays for it.

The risk changes if a key can do more than invoke models. With administrative or otherwise broad permissions, an attacker who obtains a credential may access secrets, create new identities, grant additional access, or reach connected resources, using the initial foothold to move laterally through the environment. Once an attacker uses a key to gain additional access through other identities or systems, revoking the key isn’t enough to contain the impact.

This is why safe storage, narrow permissions, and limited lifetimes matter together. Safe storage reduces the chance that an attacker finds a key. Narrow permissions limit what they can reach if they do. Expiration limits how long a single credential can remain exploitable.

[Least privilege](https://www.baseten.co/blog/least-privilege-access-for-inference-workloads/) starts with the job a credential is supposed to perform. An application that sends inference requests to one model needs permission to invoke that model. Granting that application deployment or administrative permissions raises the risk and impact of abuse.

The distinction between personal and application credentials matters here. A personal key acts with the permissions of the human who created it. That can be convenient for local testing, but it also means that a background job can inherit the engineer’s broader access. Its authentication is tied to that individual’s permissions and account lifecycle.

For production integrations, use a dedicated application identity and narrowly scoped credentials. On Baseten, [team-scoped API keys](https://docs.baseten.co/organization/teams#api-keys) allow you to create a key with permissions and a lifecycle independent of the individual who created it. You can give your agentic application a key with invoke-only access to a handful of models while reserving the ability to deploy models to your CI/CD pipeline.

Access also needs an end date. A credential should remain valid only as long as it is needed. By defining and enforcing regular key rotation procedures, you both reduce reliance on long-term keys and build the operational muscle to easily rotate your keys in the case of a compromise.

We’re adding protections at several points in a key’s lifecycle. Each addresses a different way a credential can become a risk, from a copy exposed in source code to a forgotten key that still grants access months after it’s no longer needed.

Security scanners need to distinguish credentials from other identifiers embedded in text sources like code repos or logs. As of November 9th, 2026, new Baseten API keys start with `b10_`, which gives those tools a standard pattern to run detections against. This helps Baseten, customers, and our security partners identify exposed credentials and take action.

TruffleHog now supports Baseten key detection. To that end, starting December 15th, we will automatically revoke personal keys immediately upon leak detection, and we’ll alert customers so they can quickly rotate any leaked production keys.

We also limit what an attacker could do if they ever gained access to our internal application database. Baseten stores a one-way hash of the secret portion of a key. The hash allows us to validate a key provided as part of a request without needing to persist a recoverable copy.

That’s why the full key is shown only when it is created. Customers still need to protect the copies held by their applications, but we take steps to limit the number of ways a key could be compromised.

A key created for a one-time benchmark or POC can remain in a notebook, shell history, or test script. If the stored key ever gets into the hands of an attacker, the key can still be used to gain access months or even years later.

Baseten automatically revokes personal keys after 30 days without use. New personal keys also require an expiration within 90 days, and organization admins can impose shorter limits. Inactivity revocation addresses abandoned keys, while expiration puts an end date on keys that remain in use.

For production credentials, choose an expiration that your team can support with a reliable rotation process. Team and API key management keys can be configured with separate expiration controls. See [our docs](https://docs.baseten.co/organization/api-keys#set-expiration-limits) to learn more about API expiration limits.

There are several ways to improve upon the security of long-lived keys. One approach is to use asymmetric cryptography to reduce the exposure of a secret. In this case, a client proves possession of a private key by signing a request to prove its identity to the server. This protects against man-in-the-middle attacks since the private key is never sent to the server. But a long-lived private key still needs to be stored somewhere, and an attacker who steals it can authenticate as the client.

With workload identity federation (WIF), a service presents proof of its identity from a trusted provider, typically the cloud platform underlying the client service, and exchanges it for short-lived access to the target platform.

Baseten supports [outbound OpenID Connect](https://www.baseten.co/blog/least-privilege-access-for-inference-workloads/) (OIDC) for workloads accessing external resources. For example, you can configure your AWS account to trust Baseten’s OIDC identity provider and grant your model deployment permission to read weights from your AWS S3 bucket. The model build process uses an OIDC token to request a short-lived AWS access token for that bucket. Because the authentication flow relies entirely on Baseten’s OIDC provider as the root of trust and short-lived keys, there’s no need to store or rotate an AWS access key on Baseten.

We also support inbound WIF using OIDC. This feature allows workloads outside Baseten, such as CI jobs or cloud-hosted applications, to exchange an identity from a trusted provider for short-lived access to Baseten. Customers will be able to easily configure which identity providers to allow and how trust should be delegated between workload identities and Baseten platform permissions. Workload identity federation for Baseten is also [now generally available](https://www.baseten.co/blog/let-go-of-long-lived-api-keys-with-workload-identity-federation/).

For local CLI work, use browser sign-in with `baseten auth login --web`. The CLI uses OAuth to authenticate through the browser and obtain a time-bound, personal session token. This allows developers to quickly, easily, and securely access Baseten without the need for a personal API key.

If you take one action after reading this post, review how your organization currently uses API keys. Determine which keys are actively in use, ensure they have the least-privilege permissions they need, and revoke keys and user access that are no longer needed.

- **Limit the use of personal API keys**. Personal API keys can have overly broad permissions and are tied to a user’s access and account lifecycle. Never use personal API keys for programmatic callers like production applications, CI/CD pipelines, or shared agents.
- **Scope inference keys to the models and environments they need.** Scoping access reduces the impact of a compromised key.
- **Use distinct keys per caller.** This helps avoid overly broad permissions and makes it easier to revoke or rotate an exposed key.
- **Store keys only in designated secret storage.** Never store keys in source control, container images, or logs.
- **Revoke a known exposed key immediately.** Use the key’s revoke action in API key settings. Investigate unusual activity during the exposure and other resources an attacker might have gained access to.

- **Make rotation a repeatable operation.** Use the **Recreate API key** action to replace an expiring key with a new one with the same access. Recreating a key leaves the original active, so revoke it after the new key is fully rolled out.
- **Set organization expiration limits.** Organization admins can configure maximum lifetimes for new keys. Old keys can be revoked with a one-time manual pass.
- **Use browser sign-in for human access and workload identity federation for cross-platform auth.** Move local Baseten CLI usage to `baseten auth login --web`. Leverage OIDC identity federation for applications and services authenticating to Baseten.
- **Scan for key exposure.** Enable secret scanning and push protection in your source control, and make sure scans include all reachable commit history. Use scanners with Baseten key detection and revoke any exposed credentials.

Credentials accumulate as teams experiment, deploy, and add integrations. Reviewing them regularly helps keep access aligned with your organization’s needs. Start with an audit, identify the credentials that can be retired, and narrow the permissions of those that remain. Then make rotation and expiration part of maintaining each integration.

At Baseten, we’re continuing to improve how keys are detected, protected, and retired, while expanding access through workload identity and OAuth. As those options become available for more workflows, teams can spend less effort managing permanent secrets and reduce the opportunities a leaked credential gives an attacker.
