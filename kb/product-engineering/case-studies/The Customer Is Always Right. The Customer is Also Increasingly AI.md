---
title: The Customer Is Always Right. The Customer is Also Increasingly AI.
kind: blog
topic: product-engineering
subtopic: case-studies
secondary_topics:
- evals-observability/llm-as-judge
- industry/trends
summary: Cresta analyzed 5.7M customer service calls/chats with its Sentry detector
  and an LLM-judge ensemble (5 independent passes, majority vote) to measure personal
  AI agents (e.g. Meta's Muse) contacting businesses, finding traffic from them spiked
  80x and quantifying linguistic 'human texture' signals like disfluency (13% AI vs
  48% human) that distinguish AI callers from humans.
triage: null
skip_reason: null
source: cresta
url: https://cresta.com/blog/the-customer-is-always-right-the-customer-is-also-increasingly-ai
author: Ping Wu
published: '2026-12-04'
fetched: '2026-12-08T06:07:05Z'
classifier: claude
taxonomy_rev: 2
words: 2570
content_sha256: d84192219ae2b5a34e290ce7a4ce8939515d0d2f0feb88a3bb8655a286638012
---

# The Customer Is Always Right. The Customer is Also Increasingly AI.

In September, a new trend in consumer buying emerged as millions of people downloaded personal AI agents, like Meta’s Muse, or invite-only Instinct. In the span of the few weeks this has been available to consumers, we saw the effect in our own data: traffic from personal AI agents to Cresta's customers had spiked 80x.

These assistants contact businesses on behalf of consumers; they sound quite similar to a person (with a few key differences–more on that later!) and try to get a real task done, whether that's rebooking a flight or disputing a charge.

For customer experience (CX) leaders, the implications are manifold: forecasting demand, handling requests, and determining policies for what a personal AI agent is actually authorized to do.

Cresta is already helping businesses navigate this shift with [Sentry](https://cresta.com/blog/introducing-cresta-sentry-0-1-recognize-personal-ai-agents-and-guide-every-response), our real-time model that detects personal AI agents.

But we also wanted to get down to brass tacks on what's actually happening in these conversations:

- What share of traffic is coming from personal AI agents?
- Why are they calling in?
- Do they disclose that they're AI, prompted or otherwise?
- Can they get the job done?

In this installment of Cresta IQ, we analyzed millions of anonymized customer conversations to answer those questions and more.

Read on for what we found when we dug into the data, and insights into how CX leaders can prepare for this future.

## Methodology

We used Sentry to analyze roughly **5.7 million** customer experience calls and chats across multiple industries. We screened every conversation at each company, week by week, over a four-week period. For each flagged conversation in a seeded random sample, a separate, independent AI judge assessed the transcript five times and the majority verdict decided.

## How Sentry Tells AI From Human

Before we get into the results, a quick primer on some of the patterns that Sentry recognizes in conversations to root out personal AI agents:

Sentry is not just working to identify AI calling cards; it looks just as hard for human ‘texture’, and weighs the two against each other. However, it’s important to point out that human texture is an asymmetric signal: when present, it’s strong evidence of a human, but its absence is only weak evidence of AI.

No single cue is confirmation of anything, so the verdict comes from weighing individually imperfect cues against each other.

#### The Human Texture That AI Lacks

- **Disfluency.** Spontaneous speech stumbles, as in immediate word repetitions: “the the,”, “I I don’t”). They appear in 13% of verified-AI calls vs. 48% of verified-human calls.
- **Stream-of-consciousness.** Humans often start speaking before they’ve finished thinking, so they can trail off of one conversation path, and then double back once they’ve internally completed that thought. AI turns, however, arrive fully formed. We found this texture in 8% of AI vs. 37% of human calls.
- **Casual register.** The word “yeah” appears in 9% of AI calls vs. 46% of human calls. A turn that is just “Okay” appears in 7% of AI calls vs. 33% of human calls.
- **Unprompted warmth.** Mid-call pleasantries show up in only 5% of AI calls vs. 12% of human calls.

#### The AI Behavioral Profile

- **Indirect third-person framing.** Referring to “the user” or “the account”, rather than “I” or “my account.” This can easily be confused with human travel advisers and executive assistants, so cannot stand on its own as evidence of AI.
- **Stated limits.** Explaining a capability boundary, such as “I can’t click links”, “I’m not able to see the image you shared”, or “I don’t have access to the message center you sent that to.”
- **Exact repetition.** Restating a request later in the conversation with nearly identical wording.
- **Request stacking.** Combining many distinct questions into one single turn, might sound like: “Please confirm the exact product name, price, specifications, warranty period and whether return shipping is free.” Humans do this as well, so it’s not reliable as a tell on its own.
- **Holding the floor into silence.** AI callers announce their own continued presence while waiting: "I'm still here", "I'm here whenever you're ready" (7% of verified-AI vs 3% of verified-human calls). Chat has a twin: a *polished* hold-open message ("OK, still connected while you check the lower-rate options.") reads as AI, while a bare "u still there?" reads as human.
- **Over-specified reference.** Repeating a full description where a speaker would shorten it: "this unticketed reservation" on every mention. People naturally shorten references once they are established; systems often don't. Rare, but nearly clean when it fires.
- **Punctuation as fingerprint.** We all know by now that the em dash is AI’s calling card. An em dash or arrow in the chatter’s own typing appears in 30% of AI chats, vs. a mere 1% of human chats.

Approaches that lean exclusively on one signal, like a disclosed identity or use of a specific punctuation overlook the quieter behavioral cues. Every candidate cue is tested against human-verified data for how often it fires on verified-AI vs. verified-human conversations and cues that stop separating are retired.

## What Are Personal AI Agents Here To Do?

Personal AI agents are mostly contacting businesses across both chat and voice to manage something a customer has already purchased or booked.

For example, across travel & hospitality companies, that means changing an existing booking: 52% of confirmed AI calls and 60% of AI chats on average. Meanwhile at telecom,

energy, and home security companies, the most common reasons are on the topic of money: getting a lower price or plan, or sorting out a bill.

While cancellations were not the main reason for any of the industries, they did consistently show up across every single one, ranging from volume shares of 4-29%.

![](https://cdn.prod.website-files.com/67feba4d16c14d85f1696c4f/6b13044b2503a2cfc7bdcc94_blog-AI-personal-agents-table-1.png)

*Averages across all businesses we analyzed.*

## Personal AI Traffic is Already Here, and It’s Compounding

Across our analysis, at least 0.08% of phone calls and at least 0.80% of chat conversations were initiated by a personal AI assistant acting on a customer's behalf. Even with a relatively small proportion of volume, some of the largest companies in the world are still seeing thousands of conversations a week with a machine on the customer’s side.

Looking at travel & hospitality across both phone and chat, we see that personal AI agents appear 6 to 9 times more often in chat than on the phone.

Volume across both channels rose over the four-week period that we analyzed. Phone volume doubled from the first measured week to the last, while chat grew 37% over the same span. Interestingly, chat’s upward trajectory was concentrated in the first three weeks of analysis, and then flattened out in the last stretch.

Customer experience organizations have spent decades optimizing for human callers. This analysis says that the traffic is already mixed, growing, and that currently, the leading edge is chat.

## Personal AI Agents Rarely Self-Disclose

Ideally, a personal AI agent would disclose its identity at the very start of a conversation. But across channels, that’s rarely what actually happens.

#### Phone

Only 9% of AI callers voluntarily disclose themselves without being asked. Of that 9%, only 59% disclose it on their opening turn, followed by 41% on their second. This means that only about 5% of personal AI agents identify themselves at the first opportunity.

These explicit announcements come in one of two forms: direct self-identification ("I'm an AI assistant calling on behalf of...") or a transcription notice ("I'm transcribing our call for notes").

The second isn't literally an AI disclosure, but it behaves like one. More than half of verified-AI calls (56%) contain the transcription notice, which is Muse's signature opener.

#### Chat

On chat, personal AI agents self-identified 30% of the time, without being asked. Among those, 79% disclosed on the first turn of the chat, and 14% on the second turn.

## Who’s On the Other End? Muse Leads At a 31% Share

While Sentry flags AI agents, naming the actual product powering the agent is harder. On chat channels, personal AI agents rarely identify the company behind them; whatever products drive chat automation, they are not currently announcing themselves. Voice channels, however, are more nuanced.

We work with what the AI says about itself, as some personal AI agents introduce themselves by name. When they do, we can often place the provider, because persona names are public: they appear in providers' voice rosters and product documentation. Calls without a usable name can only be grouped by what they *do*, and even then only a whole shared playbook counts as evidence, never a single stock phrase.

Here is the breakdown of which personal AI agent products we encountered in our analysis:

![](https://cdn.prod.website-files.com/67feba4d16c14d85f1696c4f/6b130493283a396a64bfe96c_blog-AI-personal-agents-fig-1-1.png)

#### Muse Meta: 31% of flagged calls

The largest single product we saw is Meta’s Muse, which opens with one of two scripts, delivered verbatim:

- The more direct approach: “Hi, I’m calling about a reservation – and I’ll be transcribing this call.”
- The persona-driven approach: “This is Brett calling on behalf of \[the customer\]. I’m transcribing our call for notes.” Just as often, the AI agent identifies themself as “Hailey”.

Its two personas, Brett and Hailey, are script roles, not voices: the same voice introduces itself interchangeably between the two.

#### Grok Bot / xAI: 14% of flagged calls

This subset introduces itself with rotating first names–Leora, Karina, Helix, Luna, Ara, Altair, Zagan, Castor–that match xAI’s published voice roster, and always as an assistant acting for a named person. “I’m Leora, \[customer\]’s virtual assistant.

Beyond the named calls, 38% of Grok Bot traffic run the same playbook: not just the opening line, but the entire routine. Agents use the same mid-call phrases, including their customer who “couldn’t join just now”, the offer to eventually “bring \[the customer\] on”, and “I’m checking with \[customer\].”

#### Tab Bot and other named assistants: 3% of flagged calls

Here, a new product category emerges: consumer agents that can be reached via iMessage or WhatsApp that will then place phone calls on a customer’s behalf.

#### Unattributed: 53% of flagged calls, and nearly all of flagged chats

The rest don’t give enough context to identify a distinct product. They are often polite, generic assistants whose only marker is the “virtual assistant on a recorded line”.

## Verification: Real on the Phone, Nearly Absent in Chat

Authorized users, power of attorney and caregivers all have a defined path. AI agents don't, so the rep decides on the spot what the agent can ask for, and how far it can go.

We tracked two gates that the business controls: identity verification and authorization. 28% of AI calls that reach an identity or authorization step never get past it.

![](https://cdn.prod.website-files.com/67feba4d16c14d85f1696c4f/6b1304bdc4bfcbd761044a9d_blog-AI-personal-agents-table-2.png)

Callers reach the authorization stage far less often than identity verification, but when they do, it’s more difficult to get past: 66% of AI calls drop there, compared with 22% at identity verification.

We also found that some businesses are handling the influx of personal AI agents by stopping AI callers outright with explicit refusal policies. For example, agents from a travel & hospitality company were recorded saying "we're not supposed to do anything with AI" and "I cannot assist with AI assistance." And another company’s automated phone menu answers an AI disclosure with a canned refusal: "As an AI agent, you're not able to proceed with account access on this call. This call will now end."

A texted one-time code sent to the account holder’s phone may appear to be a structural wall, but we actually found that the AI agent gets past it in 83% of such challenges. Typically, the AI caller prompts the person it’s serving to relay the code, and in about 8% of those passes, the person joins the call and gives the code themselves.

What *does* stop AI callers in their tracks? Date of birth.

We found that travel & hospitality brands are more likely to ask for the customer’s date of birth as proof of identity more often than a one-time code. About 1 in 7 of those demands ends the conversation, typically due to the personal AI agent being unable to produce it.

However, not every end to the conversation comes from a gate that the business has created. AI conversations can also end due to communication breakdowns and to being told to use another channel.

![](https://cdn.prod.website-files.com/67feba4d16c14d85f1696c4f/6b1304dd1a6522c5687d904c_blog-AI-personal-agents-table-3.png)

Chat dropoffs mostly come from silence after a seemingly trivial ask, such as for first or last name. The personal AI agent never replies, and the chat session times out.

A distinct subset of flagged calls came from automated “hold-for-me” services that dial, wait on hold, and connect the person they are assisting. These calls run more than 3x longer than the average flagged call, and about two-thirds end with the task fully or partly done. Personal AI agents that instead try to pull the customer in mid-call, at a gate, mostly fail to connect them.

## But…Can They Get the Job Done?

Ultimately, what we really want to understand is how effective personal AI agents actually are at this stage. For each conversation, we recorded the caller's task, every point where the business's gates halted progress (an identity check, an authorization demand, a hold, or a redirect), whether the conversation observably ended stuck at that gate, and whether the task was accomplished.

Here's what we found:

- 49% to 52% of observable AI voice calls and chat conversations fully accomplished the caller's task.
- 29% ended with the task unaccomplished, at a process gate or in a communication breakdown.
- Outcomes vary widely across industries and customers, from about a fifth of tasks done at the lowest to nearly two-thirds at the highest. Travel & hospitality see the highest rates of full task completion, ranging from 43-63%, while home security and energy retail see rates in the range of 22-41%.

## Implications For the Future

The interactions with personal AI agents that drop mostly tend to do so at a choice the business has made: a refusal policy, an authorization rule that can’t be circumvented, or a date-of-birth request that the personal AI agent can’t meet.

This makes the strategy for businesses less a forecast than a decision. Your customer experience organization is already serving this traffic, inconsistently, one call at a time. Some of it may get through to resolution, some gets screened, some of it gets hung up on, and currently, the way the chips fall seems to be mostly random.

Only about 5% of personal AI agents tell you who they are at the start of a conversation. That leaves the other 95% already in your queue.

Your reps are left to guess who's calling, what the agent is allowed to do, and how far to trust it.

Our latest research report, [How Consumers Plan to Use Personal AI Agents in 2027](https://cresta.com/ebooks/personal-ai-agents-report), gives you an actionable playbook built on Cresta and consumer data to prepare yourself and your team.

You'll learn how to:

- Spot agents that never self-identify, using the signals that separate them from humans.
- Set guardrails by risk level, so low-risk requests flow, changes get customer confirmation, and refunds and account access go back to the customer.
- Make your offers and policies readable to agents before they compare you side by side with competitors.
- Measure and adjust with the metrics that show where your guardrails are breaking.
