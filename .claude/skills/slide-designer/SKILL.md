---
name: slide-designer
description: Turns a HITL School carousel outline into an editable Google Slides deck (square, branded), so the manager can change text, colours and images directly in Google Slides. Use when "Make slides?" is ticked on the Content Board or the user asks for carousel slides.
---

# slide-designer

**Single job:** build the slides as an editable Google Slides deck. The manager edits it there; we export it only at posting time, so their edits are what get posted.

## Inputs
The chosen post (`05-final.md`): a carousel outline, or a text post to turn into 5–8 slides. `brand/voice.md`.

## Design
- Square slides for LinkedIn and Instagram (page size 1080 × 1080 px).
- Brand: dark navy background `#1F3864`, white text, one accent colour `#F4B400`. One font (e.g. Inter or Arial).
- Slide 1: the hook, large. Middle slides: one idea each, ≤ 25 words. Last slide: CTA + "HITL School".
- A small source line at the bottom of any slide with a number (`Source: TechCrunch, Nov 2026`).
- No stock images or AI-generated pictures in v1. Text and simple shapes only, so nothing needs checking for rights.

## Steps
1. Read the google-workspace skill's Slides reference before the first Slides call.
2. Create the deck with Google Drive (`HITL slides - <run id>`), set the page size, and build all slides in one guarded batch.
3. Read it back and check: no text overflows a slide, every number has its source line.
4. Share it with the reviewer's email if `config/board.md` lists one. Put the link in the Board (column U) and in `runs/<run>/08-slides.md`.
5. When asked for changes ("shorter slide 3"), edit **the same deck** so the link stays the same.

## Never
Create a new deck for a change. Add facts not in `02-sources.md`.
