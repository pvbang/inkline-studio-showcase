<div align="center">

# Inkline Studio

### Finished 8–12 minute stickman YouTube videos for $149. Or run the same engine yourself for $399.

[![Live Site](https://img.shields.io/badge/Live%20Site-inkline--studio.vercel.app-FACC15?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app)
[![2-Min Walkthrough](https://img.shields.io/badge/Watch-2--Min%20App%20Walkthrough-FACC15?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app/#walkthrough)
[![Demo Reel](https://img.shields.io/badge/Watch-70s%20Demo%20Reel-38BDF8?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app/#demo)
[![Drive Showcase](https://img.shields.io/badge/Full%20Episodes-Google%20Drive-34D399?style=for-the-badge&labelColor=0b1020)](https://drive.google.com/drive/folders/14dgSePDcfrvh-a4CMRQEFHlpK4x0GMTm)
[![Product Deck](https://img.shields.io/badge/Deck-PDF-F87171?style=for-the-badge&labelColor=0b1020)](https://inkline-studio.vercel.app/assets/Inkline-Studio-Product-Deck.pdf)

</div>

## Watch the 2-minute live app walkthrough

[![Inkline Studio 2-minute live app walkthrough](assets/walkthrough-poster.jpg)](https://inkline-studio.vercel.app/#walkthrough)

A real screen recording of the app in one take (2:08, captions burned in): Create → Animation Studio → Vision QA at 168px → export kit → pricing.

- Watch on the landing page (chapter jumps + the 70s reel): https://inkline-studio.vercel.app/#walkthrough
- Full-quality master on Google Drive: https://drive.google.com/file/d/1M61rZjJwT5kiMbQplPn_-tbPp-DZIT6z/view

---

## What you get

Hiring an editor costs $250 to $400 per video and takes days. Inkline Studio turns a topic into a ready-to-upload 1080p stickman episode: script, voiceover, captions, title, description, tags, and a thumbnail that still reads at phone size.

**18 episodes shipped so far** across two channels: Psychology & Self-Improvement, and US Retirement Finance 55+.

- Watch the 2-minute live app walkthrough: https://inkline-studio.vercel.app/#walkthrough
- Watch the 70-second reel: https://inkline-studio.vercel.app/#demo
- Full 1080p episodes on Google Drive: https://drive.google.com/drive/folders/14dgSePDcfrvh-a4CMRQEFHlpK4x0GMTm
- Read how the pipeline works: https://dev.to/pvbang/how-i-built-an-autonomous-stickman-youtube-engine-and-made-a-vision-llm-judge-thumbnails-at-168px-2hh9

> This repository is a showcase only. It has screenshots, links and pricing, and no source code. The source is sold under a commercial license.

---

## How it works

1. **Script.** An LLM writes the 8–12 minute narration, chapters and scene beats from your topic.
2. **Scene review.** Each review round renders real frames, audits the pixels, and sends precise fixes back until the scene is clean.
3. **Visuals.** 70 scene layouts, 8 visual skins, 60 widgets and 22 diagrams. Empty fields stay hidden; nothing is padded with filler text.
4. **Voice and captions.** Local Kokoro voiceover plus word-timed captions and a synced SRT. No per-video voice API bill.
5. **Thumbnail check.** Covers are rendered at 168px and 120px with the real duration badge, reviewed by a Vision model, and checked against fixed rules (6 words max, 88px headline floor, numbers must exist in the script).
6. **Export gate.** A blocking defect stops the MP4. A review round that makes the video worse gets rolled back automatically.
7. **Delivery.** 1080p H.264 CRF 18, BT.709, audio at -16 LUFS, AAC 192k.

---

## Proof in numbers

| Metric | Value | How it was measured |
|---|---|---|
| Automated tests passing | **846** tests, 147 suites, 0 failures | full test suite on the production codebase |
| Verified matrix frames | **9,674** frames, 0 crashes, 0 critical defects | `verify:full-matrix` across layouts, widgets, thumbnails and environments |
| Scene layouts | **70** active layouts | capability registry used in the prompt catalog |
| Thumbnail templates | **28** mobile-billboard layouts | thumbnail template manifest |
| Complete episodes | **18** (8 Psychology, 10 US Retirement Finance 55+) | exported 1080p episodes in the library |
| Packaging health | 17/18 projects `Packaging OK`, 100/100 thumbnail score on all 18 | built-in packaging health audit |

---

## Screenshots

### Saved Projects: 18 episodes, packaging health and YouTube publish status

![Saved projects grid](assets/01-projects-grid.jpg)

### Animation Studio: scene inspector, layout variants, voice and timeline

![Animation Studio](assets/02-studio-editor.jpg)

### Packaging panel: feed simulator at 168px and 120px plus health scores

![Packaging upgrade panel](assets/03-before-after-packaging.jpg)

### Thumbnail gallery: 12 of the 28 layouts, two niches

![Thumbnail contact sheet](assets/04-thumbnails-contact-sheet.jpg)

---

## Real portfolio: 18 complete episodes

| Psychology & Self-Improvement (MindSketch Psychology) | US Retirement Finance 55+ (Golden Years Blueprint) |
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

Watch full episodes: [Google Drive showcase](https://drive.google.com/drive/folders/14dgSePDcfrvh-a4CMRQEFHlpK4x0GMTm)

---

## Pricing

### Done-for-you videos

| Package | Price | Per video | What you get |
|---|---|---|---|
| Single Video | **$149** | $149 | 8–10 min 1080p episode, SRT, title/description/tags, tested thumbnail |
| Creator Pack | **$499** | $125 | 4 episodes with the same channel look and cast |
| Channel Pack | **$899** | $112 | 8 episodes, priority queue |
| 10-Video Starter Bundle | **$999** | $100 | Launch a new faceless channel with 10 ready episodes |

### Self-hosted license

| License | Price | Includes |
|---|---|---|
| Commercial License, Early Bird | **$399** | Self-hosted source license, commercial use, 1-on-1 setup call |
| Commercial License, Standard | **$599** | Same, after the early-bird batch |
| Agency White-Label + Setup | **$1,200+** | White-label deployment, channel tuning, priority support |

**Checkout links**

- Card or PayPal via Payhip: [Single video $149](https://payhip.com/b/kPQNp) · [Commercial license $399](https://payhip.com/b/qlMmE)
- Gumroad: [Single video $149](https://bangdev.gumroad.com/l/done-for-you-stickman-video) · [Commercial license $399](https://bangdev.gumroad.com/l/inkline-studio-license)
- Instant PayPal: [Single $149](https://paypal.me/pvbang001/149USD) · [Creator $499](https://paypal.me/pvbang001/499USD) · [Channel $899](https://paypal.me/pvbang001/899USD) · [Starter $999](https://paypal.me/pvbang001/999USD) · [License $399](https://paypal.me/pvbang001/399USD) · [Agency deposit $1,200](https://paypal.me/pvbang001/1200USD)

After paying, email your receipt and topic to **phanvanbang.dev@gmail.com** and I reply within one business day. Prefer an invoice? Wise, Payoneer and bank transfer are available. Source code is sent only after payment is confirmed.

---

## Who built this

I'm Phan Van Bang, an AI engineer in Vietnam. I've spent three years building production AI systems: multi-agent orchestration, RAG pipelines, voice AI and video automation. Inkline Studio is my own engine, built and used to ship every episode above.

- GitHub: https://github.com/pvbang
- CV: https://pvbang.github.io/cv
- LinkedIn: https://www.linkedin.com/in/pvbang
- Email: phanvanbang.dev@gmail.com

<div align="center">

<sub>© 2026 Inkline Studio. Every number on this page is measured from the production codebase. This repository contains no product source code.</sub>

</div>
