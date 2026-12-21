<div align="center">

# Inkline Studio

### Autonomous Stickman YouTube Video Engine

**8–12 minute 1080p YouTube episodes — script, storyboard, voiceover, Vision-QA'd thumbnail and MP4 — on autopilot.**

[![Live Site](https://img.shields.io/badge/Live%20Site-inkline--studio.vercel.app-FACC15?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app)
[![Demo Reel](https://img.shields.io/badge/Watch-70s%20Demo%20Reel-38BDF8?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app/#demo)
[![Drive Showcase](https://img.shields.io/badge/Full%20Episodes-Google%20Drive%20Showcase-34D399?style=for-the-badge&labelColor=0b1020)](https://drive.google.com/drive/folders/14dgSePDcfrvh-a4CMRQEFHlpK4x0GMTm)
[![Product Deck](https://img.shields.io/badge/Deck-PDF-F87171?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app/assets/Inkline-Studio-Product-Deck.pdf)

</div>

![Inkline Studio demo reel cover](assets/reel-poster.jpg)

---

## What is Inkline Studio?

Inkline Studio is a production pipeline for faceless stickman YouTube channels. It turns a topic into a complete, upload-ready episode: script, scene-by-scene storyboard, local neural voiceover, synced captions, a Vision-QA'd billboard thumbnail set, SEO packaging and a **1080p H.264 MP4** — consistently, in roughly 20 minutes per episode.

> **This repository is a showcase only.** It contains screenshots, links and pricing — no source code. Source is distributed exclusively under a Commercial License.

---

## Measured numbers (not marketing estimates)

| Metric | Value | How it was measured |
|---|---|---|
| Automated tests passing | **846** tests · 147 suites · 0 failures | full test suite on the production codebase |
| Verified visual matrix frames | **9,674** frames · 0 crashes · 0 critical defects | `verify:full-matrix` across layouts, widgets, thumbnails and environments |
| Animated scene layouts | **70** active archetypes (+ 8 `custom_stage_grid` presets) | capability registry driving the prompt catalog |
| Mobile-billboard thumbnail layouts | **28** | thumbnail template manifest |
| Complete episodes produced end-to-end | **18** (8 Psychology · 10 US Retirement Finance 55+) | exported 1080p episodes in the library |
| Packaging health | 17/18 projects `Packaging OK` · 100/100 thumbnail score on all 18 | built-in packaging health audit |

---

## What the pipeline does

```
Topic → Script → Render-aware review loop → Deterministic visuals → Local TTS + SRT → Cover QA (Vision LLM) → Fail-loud export gate → 1080p MP4
```

- **LLM decides content; code enforces contracts.** A director LLM authors the script and scenes; a render-aware review loop returns precise field patches until the render is clean (capped convergence, best-checkpoint rollback).
- **Deterministic staging after voiceover.** 70 active layouts, 8 visual skins, 60 widgets, 22 diagrams, 16:9 and 9:16 canvases. Empty template fields hide blocks instead of inventing content.
- **Local neural voiceover.** Kokoro TTS runs locally — no per-video voice API bills. Word-timed captions, viseme track and a synced SRT are generated automatically.
- **Packaging AI Engine.** A YouTube Feed Simulator renders the real 168px mobile feed and 120px studio sidebar with the true duration badge. A Vision LLM critic scores every cover, auto-repairs defects and pairs each cover with a title as distinct A/B hypotheses.
- **Fail-loud export gate.** Blocking defects stop the MP4 instead of shipping a broken video. Audio is mastered to −16 LUFS, H.264 CRF 18, BT.709, AAC 192k.
- **Resilient LLM routing.** 6 provider kinds (Gemini, OpenRouter, OpenCode, 9Router, Ollama, OpenAI-compatible) with fallback combos, cooldowns, SSRF validation and streaming circuit breakers.

---

## Screenshots

### Saved Projects — 18 episodes, packaging health & YouTube publish tracking

![Saved projects grid](assets/01-projects-grid.jpg)

### Animation Studio — scene inspector, layout variants, voice and timeline

![Animation Studio](assets/02-studio-editor.jpg)

### Packaging Upgrade — YouTube Feed Simulator at 168px / 120px + health scores

![Packaging upgrade panel](assets/03-before-after-packaging.jpg)

### Billboard Thumbnail Gallery — 12 of 28 mobile-billboard layouts, two niches

![Thumbnail contact sheet](assets/04-thumbnails-contact-sheet.jpg)

---

## Real portfolio — 18 complete episodes

| Psychology & Self-Improvement (`MindSketch Psychology`) | US Retirement Finance 55+ (`Golden Years Blueprint`) |
|---|---|
| Why One Small Ask Makes People Trust You More | One Wrong Beneficiary Box Costs Kids $80,000 |
| Why One-Word Replies Trigger Overthinking | Why Waiting 8 Years Changes Your Social Security Check |
| Why Apologizing Mid-Fight Makes It Worse | Why $300,000 in CDs Shrinks Retirement Income |
| Why Standing Still Beats Diving in Penalty Kicks | Why That Retirement Seminar Can Lock Up $200K |
| Why Personality Quizzes Feel So Accurate | Wrong Number Text Scam That Drains Retirement |
| The Vision Board Trap That Kills Motivation | Pay $60,000 or Protect Your Retirement? |
| Why a Free Hour Before a Call Feels Unusable | Why Paying Off Your Mortgage Can Backfire at 65 |
| Why Saying Yes Too Fast Gets You More Work | Why $1,000 From Your IRA Costs $400 in Tax |
| | Why a Familiar Voice Can Cost You $50K |
| | Why the 4% Rule Breaks If You Retire at the Top |

▶ **Watch full episodes:** [Google Drive showcase](https://drive.google.com/drive/folders/14dgSePDcfrvh-a4CMRQEFHlpK4x0GMTm)

---

## Pricing

### Done-For-You Videos

| Package | Price | Per video | What you get |
|---|---|---|---|
| Single Video | **$149** | $149 | 8–10 min 1080p episode · SRT · title/description/tags · Vision-QA'd thumbnail |
| Creator Pack | **$499** | $125 | 4 episodes · consistent archetype & cast |
| Channel Pack | **$899** | $112 | 8 episodes · priority queue |
| 10-Video Starter Bundle | **$999** | $100 | Launch a brand-new faceless channel with 10 ready episodes |

### Self-Hosted License

| License | Price | Includes |
|---|---|---|
| Commercial License — Early Bird | **$399** | Full self-hosted source license, commercial use, 1-on-1 setup call |
| Commercial License — Standard | **$599** | Same, after early-bird batch |
| Agency White-Label + Setup | **$1,200+** | White-label deployment, channel tuning, priority support |

**Instant checkout via PayPal (USD):**
- [Single video — $149](https://paypal.me/pvbang001/149USD) · [Creator pack 4 videos — $499](https://paypal.me/pvbang001/499USD) · [Channel pack 8 videos — $899](https://paypal.me/pvbang001/899USD) · [Starter bundle 10 videos — $999](https://paypal.me/pvbang001/999USD)
- [Commercial license (early bird) — $399](https://paypal.me/pvbang001/399USD) · [Agency white-label deposit — $1,200](https://paypal.me/pvbang001/1200USD)

After paying, email your receipt + niche/topic to phanvanbang.dev@gmail.com — we reply within 1 business day. Prefer an invoice? Wise, Payoneer or bank transfer are also accepted. Source code is delivered after payment is confirmed.

---

## Links

- 🌐 **Landing page:** https://inkline-studio.vercel.app
- 🎬 **Demo reel (70s):** https://inkline-studio.vercel.app/#demo
- 📁 **Google Drive showcase (full episodes + thumbnails):** https://drive.google.com/drive/folders/14dgSePDcfrvh-a4CMRQEFHlpK4x0GMTm
- 📄 **Product deck (PDF):** https://inkline-studio.vercel.app/assets/Inkline-Studio-Product-Deck.pdf
- ✉️ **Contact:** phanvanbang.dev@gmail.com

---

<div align="center">

**Want a sample episode for your niche?** Email [phanvanbang.dev@gmail.com](mailto:phanvanbang.dev@gmail.com?subject=Inkline%20Studio%20—%20Sample%20Episode) — reply within 1 business day.

<sub>© 2026 Inkline Studio. All figures quoted on this page are measured from the production codebase. This repository contains no product source code.</sub>

</div>
