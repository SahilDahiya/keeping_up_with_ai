---
title: Let go of long-lived API keys with workload identity federation
kind: blog
topic: product-engineering
subtopic: security
secondary_topics: []
summary: 'Introduces workload identity federation (WIF) on Baseten: workloads exchange
  a short-lived platform token (AWS, GCP, GitHub Actions) for a Baseten access token
  via a configurable trust rule, eliminating static long-lived API keys for Model
  APIs, Dedicated Inference, Sandboxes, and Training Jobs.'
triage: null
skip_reason: null
source: baseten
url: https://www.baseten.co/blog/let-go-of-long-lived-api-keys-with-workload-identity-federation/
author: Nic Slattery; Chloe Florit
published: '2026-12-10'
fetched: '2026-12-11T06:08:20Z'
classifier: claude
taxonomy_rev: 2
words: 587
content_sha256: ba8ce1fef7b3d3acdef398effaaf3b09c54b0a492c2fa296fcb70a480c489fed
---

# Let go of long-lived API keys with workload identity federation

Security
# Let go of long-lived API keys with workload identity federation

Call Baseten models without a static API key.


- Authors
- Published

Baseten now supports workload identity federation (WIF) for Model APIs, Dedicated Inference, Sandboxes, and Training Jobs. WIF lets your workloads call models on Baseten without a static API key, removing the risk of leaked secrets and key rotation overhead. Each workload gets a signed token from your identity provider, like AWS, Google Cloud, or GitHub Actions, and exchanges it with Baseten for a short-lived access token.

In this post, we'll cover why long-lived API keys are risky, how WIF works, and how to turn off API key creation for your organization.

API keys have been the standard way to authenticate with inference providers, and are typically stored in a secret or environment variable. To protect an account, keys need to be rotated periodically. Realistically, keys aren’t always rotated on schedule and can persist for longer than intended.

If a long-lived key leaks, an attacker can use it until you revoke it. Depending on the key's permissions, that can lead to:

- **Leaked data**: custom and fine-tuned models are often trained on proprietary data (e.g., a financial model tuned on internal transaction data). With a stolen key, an attacker can query the models to extract sensitive information from the training data (e.g., customer records, proprietary code).
- **Unauthorized control of your models**: a key with management permissions lets an attacker see which models you run and who has access to them. From there, they can delete models or scale a production deployment to zero.
- **Outages for your users:** an attacker can overload your models with requests and use up your capacity or rate limits, so your product slows down or fails for intended users.

WIF lets a workload exchange the token its platform already issues, such as a GitHub Actions or Google Cloud token, for a Baseten access token that expires quickly, so you don’t store a long-lived API key in CI or production.

Say you have a workload running on Google Cloud that calls a model on Baseten. That workload could be an AI agent that answers support tickets or a batch job that summarizes documents, for example.

- **You set a trust rule in Baseten.** The rule decides which workloads can call your models (or deploy and manage them) and how long their access tokens last (from 1 minute to 1 hour).
- **The workload gets a platform token from Google Cloud’s identity provider.** 
- **The workload presents that token to Baseten.** Baseten verifies it and checks whether it matches your trust rule.
- **Baseten issues a temporary access token.** The workload uses it to call Baseten. When the token expires, the workload automatically repeats steps 2–4 to get a new one.

For step-by-step instructions, including other platforms, see the [setup guide](https://docs.baseten.co/organization/workload-identity).

Once your workloads authenticate with WIF, you can choose to turn off API key creation for your organization, so no one can create a new key. Existing keys keep working, so the last step is to revoke the ones your workloads used before. After that, there are no long-lived keys left to leak.

Long-lived credentials are easy to leak, and attackers know it. WIF is one of several controls we've added to cut long-lived credentials and secure authentication. To learn more, read about API key hygiene for the keys you still use, and [keyless Hugging Face deployments](https://www.baseten.co/blog/deploy-private-hugging-face-models-without-sharing-your-access-token/).

If you want to explore keyless alternatives for your organization, [reach out](https://www.baseten.co/talk-to-us/)!
