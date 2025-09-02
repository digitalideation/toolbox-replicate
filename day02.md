# 📅 Day 2 — Audio/Video + Strategy Play + Showcase

Audience: art/design students with ZERO coding.  
Delivery: browser‑only for students (Replicate model pages). Instructor will demo chaining via JS/Python.

## 🎯 Learning outcomes (Day 2)

- Run short audio and video generations on Replicate model pages (no code).
- Keep durations and complexity small to control time/cost.
- Chain assets across modalities (image→video, caption→audio) via manual download→upload.
- Understand a basic code pipeline for chaining models in Node.js or Python.
- Collaborate in teams with prompt constraints and present a short showcase.

## ✅ Prep (facilitator)

- Ensure everyone can access Replicate and has headphones or room audio.
- Prepare a few pre‑generated audio/video samples for pacing.
- Have a visible timer ready for team rounds (5–10 minutes each).

## 🔗 Quick links (to share live)

- Text→Audio
- Text→Video
- Image→Video
- Video enhancement (stabilize, upscale, denoise)
- Utilities (trim, format convert)

## ⏱️ Cost & pace tips

- Audio: keep under 10s; ambient textures render faster; export WAV/MP3.
- Video: keep 2–4s; use simple motion prompts; avoid complex scenes.
- If queues spike, pause to curate and discuss pre‑generated examples; resume live runs later.

## 📅 Agenda

### 09:15–09:30 Recap & patterns

- Revisit chaining ideas and Day 1 takeaways
- Show 1–2 quick audio/video samples; discuss duration and prompt clarity

### 09:30–10:15 Audio mini‑play

- Goal: short ambient loop/texture (<10s)
- Use a text→audio model; lean on mood words; keep length/cost small
- Optional chain: caption an image to derive mood → generate audio
- Export two variants; name files clearly

### 10:15–10:30 Self experiments

- Navigate and test different models / options

### 10:30–10:45 Break

### 10:45–11:30 Video mini‑play

- Goal: short text→video or image→video clip (2–4s)
- Optional chain: take a Day 1 image → animate → (optional) enhance
- Keep motion simple (pan, drift, rotate); avoid complex scene changes

Tips:

- Keep durations short for faster queues and lower cost
- Use clear filenames (e.g., team_topic_stepX.ext)
- Jot down prompts/settings for each variant
- Prefer fixed model versions (owner/model:version) for reproducibility

### 11:30–12:00 Live demo — chaining with JS and Python (instructor runs code)

- Call two models sequentially and pass outputs (URLs) as inputs
- Keep models lightweight; emphasize reproducibility via fixed versions
- Demonstrate basic error handling and timing

### 12:00–13:00 Lunch

### 13:00–14:30 Game 2 — Prompt Battle Royale

- See exercise guide: [Prompt Battle Royale — Animation (Solo)](./exercises/prompt-battle-royale-animation.md)
- See concepts: [Prompt Battle Royale — concepts](./exercises/prompt-battle-royale-concepts.md)
- Keep durations short; document prompts per round

### 14:30–14:45 Break

### 14:45–16:00 Mini‑project — Audio‑Visual Postcard

- Deliverables: 1 chained image, 1 short clip (2–4s), 1 audio loop (<10s)
- Assemble into a single slide or short stitched video
- Keep filenames and prompts organized for final share

### 16:00–17:00 Show & Tell

- 60‑second pitch per team
- Light jury using the rubric; celebratory wrap‑up

## 🧪 Live demo snippets (instructor / untested dummy code)

Node.js (chaining example: image → remove BG → image→video)

```js
// Requires: Node 18+, `npm i replicate dotenv`
// .env: REPLICATE_API_TOKEN=YOUR_TOKEN
import 'dotenv/config';
import Replicate from 'replicate';

const replicate = new Replicate({ auth: process.env.REPLICATE_API_TOKEN });

// 1) Generate an image (replace with exact model:version from Replicate)
const imageGen = await replicate.run('owner/image-model:version', {
  input: { prompt: 'minimalist sculpture in soft studio light' },
});
// Many image models return an array of URLs
const imageUrl = Array.isArray(imageGen) ? imageGen[0] : imageGen;

// 2) Remove background (replace with exact model:version)
const cutout = await replicate.run('owner/rembg-model:version', {
  input: { image: imageUrl },
});

// 3) Animate image to short video (replace with exact model:version)
const video = await replicate.run('owner/image-to-video:version', {
  input: {
    image: cutout, // pass URL
    num_frames: 16, // keep short to save cost/time
  },
});

console.log({ imageUrl, cutout, video });
```

Python (chaining example: caption → text→audio)

```python
# Requires: Python 3.10+, `pip install replicate python-dotenv`
# .env: REPLICATE_API_TOKEN=YOUR_TOKEN
import replicate
from dotenv import load_dotenv
load_dotenv()

# 1) (Optional) Caption an image to derive mood/keywords (replace with exact model:version)
caption = replicate.run("owner/image-caption:version", input={
    "image": "https://example.com/your_image.png"
})
print("Caption:", caption)

# 2) Generate short audio loop from text (replace with exact model:version)
audio = replicate.run("owner/text-to-audio:version", input={
    "prompt": f"ambient texture: {caption}",
    "duration": 8  # seconds
})
print("Audio:", audio)
```

Notes:

- Always copy the exact model identifier with version from the model’s page (owner/model:version) for reproducible runs.
- Most models accept URLs. Use outputs from the previous step directly if they are URLs; otherwise, download→upload.
- Keep durations low (audio <10s, video 2–4s) to manage queues and costs.

## 🧰 Materials

- Headphones or room speakers
- Visible timer for rounds
- A few pre‑generated audio/video samples for pacing backups

## 🧑‍🏫 Facilitation tips

- Always have pre‑generated samples ready to play
- Keep durations short to control time/cost
- If queues spike, switch to curation/discussion until wait times drop
- Encourage iteration: one parameter at a time; compare variants side‑by‑side
