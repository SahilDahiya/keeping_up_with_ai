---
title: Evaluating and tuning GPT-Live conversations with Audio Understanding
kind: blog
topic: evals-observability
subtopic: evaluation
secondary_topics:
- models/multimodal
summary: Uses OpenAI's Audio Understanding model via the Responses API to evaluate
  GPT-Live voice-agent recordings for pronunciation, accent, and tone drift, pinpointing
  timestamps to replay and automating a tune-rerun-compare loop over session instructions
  and voice descriptions.
triage: null
skip_reason: null
source: openai-devs
url: https://developers.openai.com/blog/evaluating-gpt-live-with-audio-understanding/
author: null
published: '2026-12-11'
fetched: '2026-12-12T06:07:10Z'
classifier: claude
taxonomy_rev: 2
words: 1982
content_sha256: 467d6dc5558b7d9ed945fee24d4884b20685858c6c6b1626d906f239c0e4f30c
---

# Evaluating and tuning GPT-Live conversations with Audio Understanding

Imagine you’re building a multilingual shopping assistant. A customer calls to ask if their order will arrive before a trip. The assistant greets them by name, checks the delivery date, and confirms the package will arrive in time. From the transcript, the call looks like a success!

But then you listen to the recording. The assistant mispronounces the customer’s name twice: once in the greeting and again when it says goodbye.

Other differences can be harder to catch: a voice can sound natural and still miss the regional accent you chose. An assistant might gradually pick up the caller’s dialect, even when you want it to keep the dialect and personality you chose for your brand.

How do you spot those differences when you don’t speak every language your agent supports? Even in a language you know well, you probably don’t want to listen to hundreds of test calls every time you change a prompt.

We use Audio Understanding to evaluate GPT-Live recordings and pinpoint the moments worth replaying. You can also automate the tuning loop. An agent can use that feedback to revise a session instruction or custom voice description, rerun the same test, and compare the new recording with the original.

## What to listen for in a recording

Through the Responses API, we give Audio Understanding a recording and a specific question about how the assistant sounds. We ask it to describe what it hears and give us timestamps so we can replay those moments.

### Testing a pronunciation cue with the same voice

We liked the voice of our shopping assistant, but it mispronounced *Lakshmi* twice in a short Hindi passage. Audio Understanding suggested a pronunciation cue. We put it in the session instructions and had the same voice read the passage again.

First reading

**Model finding.** Both mentions differed from the requested pronunciation.

## Session instruction

Speak Hindi.

## Passage

कल मेरी मुलाकात Lakshmi से हुई। आज Lakshmi से फिर बात करने का समय है।

With pronunciation cue

**Model finding.** Both mentions matched the requested pronunciation.

## Session instruction

लक्ष्मी — अंत में ‘क्ष्मी’, ‘क्ष्माई’ नहीं

The cue tells the assistant how to pronounce the end of the name.

## Passage

कल मेरी मुलाकात Lakshmi से हुई। आज Lakshmi से फिर बात करने का समय है।

In a blind comparison, Audio Understanding preferred the second take for both mentions of *Lakshmi* and rated the overall Hindi delivery a tie.

### Tuning a custom voice for a regional accent

We wanted an accent familiar to listeners in central and northern Spain. Our baseline voice sounded natural, but Audio Understanding gave it just **1.3/5 for regional fit**.

We used Codex to automate the tuning loop. In each round, Audio Understanding scored three excerpts from each new recording, compared the scores with the baseline, and flagged what sounded off. Based on that feedback, Codex revised the voice description, created a new voice with [prompt-to-voice](https://developers.openai.com/api/docs/guides/custom-voices#create-a-voice-from-a-description), and had it read the same passage.

That let us compare each new voice with the best one so far without listening to every take ourselves. Here are the baseline and two voices from later rounds.

Baseline

## Voice description

An adult woman with a warm, clear mid-range voice and a relaxed, friendly manner. She speaks Spanish naturally, with smooth connected speech and comfortable conversational pacing. Her delivery is helpful and grounded, like a thoughtful shopping assistant, without sounding like an advertisement.

Peninsular Spanish

## Voice description

An adult woman with a warm, clear mid-range voice and a relaxed, friendly manner. She speaks Peninsular Spanish naturally, with smooth connected speech and comfortable conversational pacing. Her delivery is helpful and grounded, like a thoughtful shopping assistant, without sounding like an advertisement.

Madrid + pronunciation

## Voice description

An adult woman from Madrid, as a fictional voice brief, with a warm, clear mid-range voice and a relaxed, friendly manner. She speaks natural central/northern Peninsular Spanish, distinguishing s /s/ from z and c before e/i /θ/: keep s as /s/ in selección, and use /θ/ for the relevant c or z in selección, ciudad, precio, zapatillas, azul and cintura. Pronunciation is easy and unforced, never exaggerated or theatrical. She uses smooth connected phrasing and comfortable conversational pacing, with varied, sense-led pauses and relaxed conversational endings rather than uniformly shaped read-aloud cadences, without slowing down to spell words out. Her delivery is helpful and grounded, like a thoughtful shopping assistant, without sounding like an advertisement.

| Average model scores out of five across three excerpts per voice |  |  |  | 
|---|---|---|---|
| Model judgment | Baseline | Peninsular | Madrid | 
|---|---|---|---|
| Regional fit | 1.3/5 | 2.0/5 | 5.0/5 | 
| Naturalness | 4.0/5 | 4.0/5 | 4.0/5 | 
| Pace & pauses | 4.3/5 | 4.7/5 | 4.7/5 | 
| Clarity | 5.0/5 | 5.0/5 | 5.0/5 | 
| Consistency | 5.0/5 | 5.0/5 | 5.0/5 | 

If we’d scored only naturalness, all three voices would have tied at **4/5**. Scoring regional fit separately showed how much closer we got to the accent we wanted. The Peninsular Spanish voice scored **2/5**, while the Madrid voice scored **5/5 in all three excerpts**.

### Checking for dialect drift across a call

We tuned a custom voice to reply in Gulf Arabic (Khaleeji) regardless of the caller’s dialect. A single turn can tell us whether the assistant sounds Khaleeji. It takes a longer call to catch a gradual shift toward the caller’s dialect.

We used GPT-Live to generate synthetic conversations of at least five turns. As in the Spanish example, we used Audio Understanding’s feedback to refine the voice and prompt, then tested again. We kept the combination that maintained the dialect most consistently.

In two of our key tests, callers placed the same coffee order. One spoke Egyptian Arabic and the other spoke Levantine Arabic.

Egyptian caller

Levantine caller

| Audio Understanding scores by caller dialect |  |  | 
|---|---|---|
| Model judgment | Egyptian caller | Levantine caller | 
|---|---|---|
| Overall Khaleeji dialect fit | 5 of 5 replies | 5 of 5 replies | 
| Khaleeji pronunciation and rhythm | 5 of 5 replies | 5 of 5 replies | 
| Khaleeji consistency | ✓ | ✓ | 

Audio Understanding checked each reply for Khaleeji wording, pronunciation, and rhythm. After review, all ten replies across both calls met our criteria for Gulf Arabic.

## How to tune a voice

Whether we’re adjusting an existing voice or creating a new one, we start by recording a passage or a call. We ask Audio Understanding what sounds off, make one change, and test again.

**Design a new voice**

Use prompt-to-voice to create a candidate from a description.

**Correct pronunciation**

Keep the existing voice. Choose a word and how it should sound.

**GPT-Live**

Record a passage or reply.

**Audio Understanding**

Listen for the target quality. Keep the result or test an edit.

**Revise the description**

Create a new voice ID. Compare both voices on a fresh passage.

**Add a session cue**

Keep the same voice ID. Reread the original passage with the cue.

After either edit, return to GPT-Live to record again and compare the results.

### Deciding which prompt to change

If you like the voice but want to change how it handles a particular word or situation, the [session instructions](https://developers.openai.com/api/docs/guides/live-prompting#personality) are a good place to start. That’s how we corrected the pronunciation of *Lakshmi* without changing voices.

If you hear the same pattern across many words, it may be worth revising the [voice description](https://developers.openai.com/api/docs/guides/custom-voices#create-a-voice-from-a-description) and generating a new voice. For the Madrid voice, we added examples of how a local speaker would pronounce common words. We kept the passage and reading instructions the same so we could hear what changed.

### Comparing one change at a time

If you change both the voice and the session instructions, it can be hard to tell which change helped. You can try all four combinations with the same caller recordings to hear the effect of each change on its own and how the two work together.

| Voice | Original instructions | Revised instructions | 
|---|---|---|
| Original voice | Baseline | Only the instructions change | 
| New voice | Only the voice changes | Both change | 

## How to evaluate the next recording

### Defining what a listener can judge

You can define what success sounds like before you start evaluating. A numerical scale works well for comparing voices. If you want to know whether a reply meets a specific requirement, a rubric can make that judgment easier.

For pacing, a **Full pass** means connected phrases, meaningful pauses, and complete endings. One awkward pause might earn a **Partial pass**. Repeated breaks that make the reply hard to follow could earn a **Fail**.

Here are the questions we ask about a shopping call.

| Criterion | What to listen for or check | 
|---|---|
| Task and instruction fidelity | Do names, quantities, and units match the reference facts? Do application records confirm the actions the assistant says it completed? | 
| Pronunciation and intelligibility | Is each important word clear? Does its pronunciation match one of the accepted variants? | 
| Naturalness and pacing | Do phrases flow together, with meaningful pauses and complete endings? | 
| Speaker consistency | Does the voice’s pitch, texture, or rhythm change across recordings? | 
| Audio quality | Do you hear clipping, echo, metallic sounds, or broken words? | 
| Interaction behavior | How does the assistant acknowledge the caller and recover from interruptions? What do event and playback timestamps show about turn-taking? | 
| Language policy | Does the assistant use the requested language throughout the reply, including the closing? | 
| Regional or style fit | Do the wording, pronunciation, and register fit the region or style you chose? | 

If a criterion doesn’t apply to the call or there’s too little evidence to score it, you can mark it **Not applicable** and leave it out of the overall score.

### Calibrating Audio Understanding against human feedback

For a fair comparison, you can give Audio Understanding the recording with the turns in order, your criteria, and any reference facts or pronunciation targets it needs. Leaving out voice names, generation prompts, and previous scores helps keep the focus on what listeners can hear.

It helps to have listeners who know the language and the task score the same clips independently. Clips that are hard to judge can be especially useful. If the scores differ, you can replay the clip together and discuss what each listener heard. If that discussion leads you to revise the criteria, it’s worth scoring the clips again.

## Trying it with your own recordings

You might start with one thing you’d like to improve in a recorded call. After changing one instruction or part of the voice description, you can replay the same caller turns and ask Audio Understanding to compare the recordings without revealing which came first. What improved? Did anything get worse?

If you’d like to automate the loop, you can give Codex a goal and a stopping point. Here’s an example for our shopping assistant.

> Tune the shopping assistant’s GPT-Live voice using the rubric above. In each round, change one session instruction or revise the voice description and generate a new voice. Replay the same caller recordings and use Audio Understanding to score the replies against the rubric. Compare the results with the best run so far. Save the prompts, voice IDs, recordings, and scores. Stop after ten rounds or when every relevant criterion earns a Full pass. Flag any regressions and anything you couldn’t score.

Two calls can have the same transcript and yet leave a customer with very different impressions. Thanks to Audio Understanding, you can use details you hear in one call to create checks, run them across hundreds of other calls, and improve your audio-based experiences.
