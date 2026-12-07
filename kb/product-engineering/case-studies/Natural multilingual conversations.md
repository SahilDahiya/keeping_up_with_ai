---
title: Natural multilingual conversations
kind: blog
topic: product-engineering
subtopic: case-studies
secondary_topics:
- evals-observability/llm-as-judge
summary: Sierra's voice agents detect mid-call language switches by running caller
  speech through several language-specific models in parallel (e.g. for Cantonese,
  Tagalog) and using a separate judge model to pick the most accurate result and recommend
  the reply language; the judge weighs multiple prior turns rather than single utterances
  so a stray foreign word, brand name, or short reply doesn't trigger a false switch.
triage: null
skip_reason: null
source: sierra
url: https://sierra.ai/blog/natural-multilingual-conversations
author: Audrey Adeline; Austin Woon
published: '2026-12-06'
fetched: '2026-12-07T06:09:37Z'
classifier: claude
taxonomy_rev: 2
words: 532
content_sha256: ce66c6ffd047813fa9717b91b6fae1a4704392374ff1b6c80990199871437de1
---

# Natural multilingual conversations

# Natural multilingual conversations

Some customers don’t just speak multiple languages, they switch between them when talking on the phone. A few will explicitly ask to switch languages, but most won’t. They simply start speaking another language, sometimes for a few words and sometimes for the rest of the call. Either way, the agent needs to keep up.

Phone menus sidestep the problem by forcing customers to pick a language up front: “Press 1 for English, press 2 for Spanish.” But once they choose, they’re locked in, even if they want to switch partway through the call. Some voice AI agents fall into the opposite trap: they switch languages when they shouldn’t, set off by a misheard word, a brand name, or a quick “okay,” leaving customers confused and frustrated.

Voice agents built on Sierra can now handle these nuances out of the box, following callers into a new language whether or not they ask — making the whole experience feel more natural and human. Getting this right meant understanding each language well, and telling a real switch from a passing word.

## **Understanding each language**

The best model for one language is rarely the best for another, and for languages like Cantonese or Tagalog the strongest are often developed by specialist providers. So early in the call, Sierra runs the customer’s words through several models, each suited to one of the languages the agent supports. A separate AI model acts as a judge, comparing the results and passing the most accurate one to the agent. Once the language is settled, the agent uses the model for that language. Because Sierra isn’t tied to one provider, the agent can use the best available model for every language.

Since the judge can see the whole conversation, it also recommends which language the agent should reply in. For example, if a caller who started in Tagalog moves into English partway through, the judge picks up the change and the agent follows without the caller having to ask.

## **Ignoring false switches**

Following the caller only works if the agent can tell a real switch from a stray word. Short replies, names, and brands can all trigger a language switch nobody asked for. For example, a caller speaking Cantonese might mention an English product name, but that doesn’t mean they want the rest of the call in English.

To avoid unnecessary back and forth, the agent identifies the caller’s primary language early on and keeps that in mind as the conversation goes on. Instead of judging each turn on its own, it looks at earlier turns to decide whether the caller actually wants to switch. Because a few words in another language aren’t enough to move it, the agent avoids incorrect switches while keeping responses fast. In addition, if a caller does ask to switch, the agent can change languages right away, even if they ask in the language they’ve been speaking.

With this approach, you can say goodbye to language-selection menus. The conversation becomes the interface, one customers don’t have to learn or direct because it learns them.

Language detection and switching is available today for Sierra voice agents. [Contact us](https://sierra.ai/learn-more) to learn more.
