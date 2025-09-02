# 🎲 Artistic Telephone — Qwen Image Edit Variant (Class‑wide)

Model: Qwen Image Edit — https://replicate.com/qwen/qwen-image-edit  
Audience: art/design students with ZERO coding  
Delivery: browser‑only via Replicate model page

## 🎯 Purpose

- Practice instruction‑based image editing (global vs local/masked)
- Explore cumulative edits and “interpretation drift” while only passing images
- Keep the process simple with a class‑wide chain and minimal filenames

## ⏱️ Timing

- 35–45 minutes total (adaptable)
- 3 rounds × ~8–10 min + 5–10 min debrief

## ✅ Setup (Class‑wide)

- Label seats S01, S02, …, SNN (tape on desks)
- Passing direction: clockwise (S01 → S02 → S03 → … → SNN → S01)
- Shared Dropbox/Drive folder (single folder for the whole class)
- Each student/team uses Replicate model pages (no code)
- Start with either:
  - A common starter image (instructor provides), or
  - Each seat creates a starter in Round 1 (recommended for variety)

## ▶️ Flow (suggestions)

### Round 1 — Global Style/Color Pass

- Goal: set mood without changing the subject identity
- Examples:
  - “Make it dusk with warm orange–purple tones; slightly softer contrast”
  - “Convert to watercolor style with subtle paper texture”
- Tip: keep edits moderate; avoid structural changes

### Round 2 — Composition/Background Pass

- Goal: change scene or layout while preserving subject
- Use mask to protect the subject OR do a careful global edit
- Examples:
  - “Replace background with a minimalist studio backdrop, soft shadows”
  - “Widen canvas with negative space on the right”

### Round 3 — Semantic Detail/Story Pass

- Goal: add an element or transform a detail to suggest a story beat
- Examples:
  - “Place a small origami crane on the subject’s shoulder”
  - “Add gentle rain with reflective puddles; keep subject dry”

### Optional Round 4 — Consistency/Polish

- Goal: unify style and reduce artifacts
- Example: “Harmonize colors, reduce edge artifacts, subtle vignette”

## 🧩 Qwen Image Edit — Quick Steps

1. Open the model page, upload the current image from the shared folder
2. Type a clear instruction (one intent per round)
3. Optional: paint a rough mask to protect/target areas (don’t chase perfect edges)
4. Generate, review; if “overcooked,” soften language (e.g., “slight,” “subtle”)
5. Download result and save with the required filename pattern for your round

## 📝 Rules

- Pass only the image between rounds
- Use simple class-wide filenames in a shared folder:
  - Round 1: SXX.png (e.g., S01.png)
  - Round 2: S<anchor>\_S<you>.png (e.g., S01_S02.png)
  - Round 3: S<anchor>\_S<prev>\_S<you>.png (e.g., S01_S02_S03.png)
  - Optional final: add \_FINAL (e.g., S01_S02_S03_FINAL.png)
  - Variants: add -2, -3 (e.g., S01_S02-2.png); never overwrite existing files
- Record prompts/settings after each round for reflection and gallery captions
- Do not overwrite existing files; always save a new filename

## 🧪 Tips

- One change per round → clearer cumulative effect
- Prefer gentle, intentional edits to preserve subject continuity
- If queues spike, pause to critique current outputs; resume runs later

## 🏁 Deliverables

- A image chain labeled by seat IDs (e.g., S01.png → S01_S02.png → S01_S02_S03.png)
- Quick reveal slide: start image + each edited image + hidden instructions (revealed at end)
- 60‑second reflection: What changed most? What stayed consistent?

## 🗳️ Light Voting (optional)

- Best cumulative story
- Cleanest local edit (masking finesse)
- Most elegant color/mood transformation
