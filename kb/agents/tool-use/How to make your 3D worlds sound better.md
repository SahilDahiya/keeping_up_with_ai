---
title: How to make your 3D worlds sound better
kind: blog
topic: agents
subtopic: tool-use
secondary_topics:
- models/multimodal
- product-engineering/case-studies
summary: 'Case study of OpenAI''s Codex agent (GPT-6.3 Astra) generating spatial audio
  for 3D browser worlds: it writes per-sound prompts for a separate audio-generation
  model, listens to the output with audio understanding, and iteratively refines the
  prompt based on what it hears, inside a custom WebAssembly binaural renderer using
  HRTFs and convolution reverb.'
triage: null
skip_reason: null
source: openai-devs
url: https://developers.openai.com/blog/how-to-make-your-3d-worlds-sound-better/
author: null
published: '2026-12-29'
fetched: '2026-12-30T06:06:18Z'
classifier: claude
taxonomy_rev: 2
words: 972
content_sha256: 1e18cf5b227972cc44f805832bb839160cb35b5777fb121709c3a41f49eea162
---

# How to make your 3D worlds sound better

In ChatGPT and Codex, you can now generate and layer realistic sound effects, ambience, dialogue, and instrumental music for your 3D worlds.

When you describe a scene to [GPT-6.3 Astra](https://developers.openai.com/codex/whats-new/gpt-63-astra), it can write a prompt for each sound. Astra sends those prompts to a new [audio model](https://deploymentsafety.openai.com/sound) that generates the clips in high-fidelity stereo.

With audio understanding, Astra can listen to each clip and refine its prompt based on what it hears. It can then ask the audio model for another take, listen again, and check whether the new take is closer to what you had in mind.

To get started, describe what you want to hear and how it should change as you move through the world.

## Weightless

I’ve always wanted to explore the International Space Station. And I’ve always wondered what it would feel like to be weightless. So I recreated the ISS with Codex and GPT-6.3 Astra.

What I love about 3D sound in microgravity is how much a single sound can tell you about the way you’re moving.

Put on your headphones and press play. As you drift past a pump, listen to its hum fade behind you.

To recreate the station, Astra used audio and video understanding to study technical drawings, footage from astronaut tours, and audio recordings from aboard the ISS.

We went pretty far with binaural audio. Astra built a custom WebAssembly renderer that runs inside an `AudioWorklet`, part of the browser’s [Web Audio API](https://www.w3.org/TR/webaudio/). The renderer uses measured head-related transfer functions (HRTFs) to simulate how sound reaches each of your ears from different directions and distances.

As you float through the station, the engine continuously recalculates how sounds travel through open hatches, around equipment racks, and off the walls. Even the seven windows of the Cupola have their own reflections.

**Try this prompt with Astra**

**Astra’s audio prompts**

**What we got**

One of my favorite details is Astrobee, the little robot that flies overhead around 0:43. You can still hear where it’s going after it leaves the frame.

The first recording of Astrobee’s motor was almost silent. Astra asked for another take, this time specifying a “loud, clear, close-up recording” with the microphone right beside the motor.

Astra cut a five-second loop from that second recording and attached a copy to each of Astrobee’s two fans. As the robot adjusts its thrust, the pitch and volume of each fan change independently.

[Explore Weightless in your browser.](https://weightless.openai.chatgpt.site/)

## Afterlight

With Astra, [Thomas Ricouard](https://x.com/Dimillian) created [an immersive 3D world](https://developers.openai.com/blog/building-afterlight-with-astra) called [Afterlight](https://afterlight-piscine-des-ormes.openai.chatgpt.site/). It runs a custom spatial audio engine built entirely on the Web Audio API.

The engine uses convolution reverb to recreate the acoustics of each room. In Bassin 2, you can hear how big the room is from the echo of a single splash. As your ears dip below the surface, the echoes give way to a low rumble and the sound of bubbles. When you surface, the whole room comes rushing back.

Astra wrote the code that times the splashes to a swimmer’s strokes. In another scene, it synced an orchestral score with a simulated change in gravity. The browser mixes everything in real time.

Thomas shared two examples of how Astra turned his description of a scene into a prompt for each sound.

### L’Apesanteur

Pay attention to the orchestra just before the water falls back into the pool.

**What Thomas asked Astra**

**Astra’s audio prompts**

**What we got**

Astra listened to the 96-second orchestral score and found a natural break near the end. It synced that break with the gravity simulation in Afterlight. As the water hangs in the air, the orchestra holds its notes. Around 0:17, just before the water crashes back into the pool, everything goes almost silent.

[Watch the water rise in L’Apesanteur.](https://afterlight-piscine-des-ormes.openai.chatgpt.site/?start=apesanteur)

### Bassin 2

Listen carefully to the underwater transition.

**What Thomas asked Astra**

**Astra’s audio prompts**

**What we got**

Astra used separate recordings for swimming at the surface and underwater. The engine tracks the position of your ears relative to the waterline. Over just eight centimeters, it crossfades between the recordings while a low-pass filter muffles the sounds of the room.

The rush of bubbles as you go under and the splash as you come up for air each have their own recording.

## Razorline

In Razorline, which [Justin Ankrom](https://x.com/jankrom123) built with GPT-6.3 Astra, you fly through different landscapes in a wingsuit.

Justin wanted you to feel the nerves before you jump, the rush of skimming the treetops, the panic when you fly into a storm, and the relief when you make it through.

### Holding your breath under a rock arch

Listen for rain on the pilot’s visor, then a crack of thunder. As the arch comes into view around 0:37, listen to his breathing.

**What Justin asked Astra**

**Astra’s audio prompts**

Astra asked for a second of silence between the rain and the thunder so it could split the recording and loop just the rain. It kept the pilot’s breathing separate so he could hold his breath until you cleared the arch.

**What we got**

On the Carve map, lightning flashes over the Alps. Half a second later, the wind and rain dip so you can hear the crack of thunder. As the rock fills the screen, the pilot takes two quick gulps of air. You can still hear the wind, but he holds his breath until you clear the arch.

In the first version, the pilot let out a long sigh when he reached the sunlight. Justin told Astra, “The sigh at the end feels a little bit out of place.” Astra replaced it with two small breaths. You hear him start breathing again while he’s still flying at full speed.

[Fly through the Alps in Razorline.](https://razorline.openai.chatgpt.site/)

Ok, now it’s your turn. I can’t wait to see (and hear!) what you’ll build.
