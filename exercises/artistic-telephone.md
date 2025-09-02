# 🎲 Artistic Telephone — Exercise Guide

Audience: art/design students with ZERO coding  
Delivery: browser-only via Replicate model pages

## 🎯 Purpose

- Practice prompt craft (subject, style, composition, negatives)
- Experience interpretation drift across a chain
- Encourage fast iteration and creative risk-taking

## ⏱️ Timing

- Suggested Day 1 block: 13:00–14:30 (adapt as needed)
- Three rounds (~10 minutes each) + 10 minutes debrief + buffer

## ✅ Setup

- Label seats S01, S02, …, SNN (tape on desks)
- Passing direction: clockwise (S01 → S02 → S03 → … → SNN → S01)
- Shared Dropbox/Drive folder (single folder for the whole class)
- Each student/team uses Replicate model pages (no code)
- Keep parameters light; prefer small resolutions to save time/cost
- Optional: prepare a few pre-generated images in case queues spike

## ▶️ Flow

- Round 1 (A): Write a secret prompt → generate images → pass 1 image only to B
- Round 2 (B): Interpret the received image → create a new prompt → generate → pass image only to C
- Round 3 (C): Rinse and repeat...

## 📝 Rules

- Pass only the image between rounds (no prompt leakage)
- Use simple class-wide filenames in a shared folder:
  - Round 1: SXX.png (e.g., S01.png)
  - Round 2: S<anchor>\_S<you>.png (e.g., S01_S02.png)
  - Round 3: S<anchor>\_S<prev>\_S<you>.png (e.g., S01_S02_S03.png)
  - Optional final: add \_FINAL (e.g., S01_S02_S03_FINAL.png)
  - Variants: add -2, -3 (e.g., S01_S02-2.png); never overwrite existing files
- Record prompts/settings after each round for reflection and gallery captions
- Do not overwrite existing files; always save a new filename

## 🧪 Tips

- Begin with simple, descriptive prompts; use negatives to constrain
- Prefer fixed model versions (owner/model:version) for reproducibility
- If queues spike: pause for group critique with existing outputs; resume runs later
- Encourage playful interpretation — surprising deviations are part of the fun

## 🏁 Deliverables

- Chain of images + prompts/notes for each step
- Short reflection on concept drift and what changed at each step

## 🗳️ Light Voting (optional)

- Most surprising transformation
- Best interpretation of source
- Strongest final image
