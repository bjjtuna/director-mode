# `director-mode` — Stop "Vibe Coding." Direct With Intent.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Works With](https://img.shields.io/badge/Works%20With-Claude%20Code%20%7C%20Antigravity%20%7C%20Codex%20%7C%20Cursor%20%7C%20Gemini%20CLI-blue.svg)](#quick-install)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-brightgreen.svg)](#)

**Speak plain English — your AI translates your intent into exact senior industry terminology and testable specs before building, then teaches you the real terms in one friendly line.**

![director-mode: Stop 'vibe coding.' Stop LLMs from playing dumb.](assets/director-mode-card.jpg)

---

## The Problem: LLMs Play Dumb Until You Know the Password

LLMs already know every senior term in software engineering, game dev, 3D art, UX design, finance, and operations. **The bug is register mirroring:** when you talk casually (*"test it like a regular person"*), the model mirrors your casual tone and takes sloppy shortcuts.

This hit the mainstream during **xQc's live game-making streams**, when real senior engineers (Lauren Tan and Thariq Shihipar) jumped on a call to coach him: stop giving loose descriptions and start using exact terms like **"user journey"** and **"end-to-end."**

That moment exposed two things at once:
1. **"Vibe coding" is the wrong label.** Serious non-technical builders aren't winging it and hoping AI gets lucky — they are **directing a vision**, organizing agents, and testing real results.
2. **You shouldn't have to memorize 10,000 industry terms** just to stop an expert AI from playing dumb.

*(Evolved from an earlier prompt-craft skill called **Alchemy** — tightened into **`director-mode`** so every casual instruction becomes a concrete, verifiable senior specification across **any** field.)*

---

## How `director-mode` Works

```text
  YOU (Plain English / Voice / Real Vision)
                    │
                    ▼
   ┌───────────────────────────────────────────────┐
   │             director-mode SKILL               │
   │  1. Decodes your real intent                  │
   │  2. Translates into Senior Industry Terms     │
   │     + concrete measurable pass/fail checks    │
   │  3. Teaches you the real term in 1 line       │
   └───────────────────────────────────────────────┘
                    │
                    ▼
  AI AGENTS / BUILDERS (Senior Specialist Mode)
  → Clean execution on Round 1 instead of Round 5
                    │
                    ▼
  YOU (Plain-English Results + 1 Real Term Learned)
```

### Real Before vs. After Examples

| What You Say (Plain English) | What `director-mode` Feeds the Agent (Senior Spec) | 1-Line Coaching Shown to You |
|---|---|---|
| *"Test it like a regular person would."* | Run a **deterministic user-journey E2E test** on a fresh browser profile across desktop (`1440×900`) and mobile viewports, asserting zero uncaught console errors and full state transitions. | *"Good call — in engineering, what you're asking for is a **user-journey E2E test**, so I'm running it under that spec."* |
| *"Don't make the building look like a fake film set."* | Author **closed manifold 3D geometry** with non-inverted normals, terrain-raycast grounded plinths, and matched physics collision hulls. | *"In 3D art, that's called **closed manifold geometry** with **collision parity** — putting that straight into the build spec."* |
| *"Stop the button from charging twice if I double-click."* | Enforce **idempotent, lock-guarded mutation** keyed by a unique `transactionId`, with pending-state UI disable and atomic deduplication. | *"In backend dev, that's called **idempotency** — I'll guard the handler with a unique request ID so double-clicks can't charge twice."* |
| *"Make the screen feel less cramped and sketchy."* | Establish a **clear visual hierarchy** with `>= 44 px` touch targets, `4.5:1` WCAG AA contrast, consistent `8 px` spacing rhythm, and one primary CTA above the fold. | *"In product design, you're asking for tighter **visual hierarchy** and **WCAG contrast** — tuning the layout to those targets."* |

Works across **any discipline**: software engineering, QA, game dev & 3D, UI/UX design, product strategy, DevOps, data analysis, writing, and business operations.

---

## Quick Install

### Claude Code (Plugin Marketplace)
```bash
/plugin marketplace add bjjtuna/director-mode
/plugin install director-mode@director-mode
```

### Universal Agent Skills CLI (Claude Code, Antigravity, Cursor, Codex, Gemini CLI, Windsurf)
```bash
npx skills add bjjtuna/director-mode
```

### Manual Drop-In (Works Everywhere)
Copy `skills/director-mode/` into your project's `.agents/skills/` or `.claude/skills/` folder. Zero dependencies, tiny token footprint (progressive disclosure loads reference tables only when needed).

---

## Why This Isn't Another "Act Like a 10x Engineer" Prompt

Generic persona prompts only change the AI's **tone**, not its **specification**. `director-mode` enforces three hard rules:

1. **Anti-Fluff Guard:** Never sprinkle buzzwords into a vague prompt. Every technical term MUST be paired with a concrete file, invariant, metric, or pass/fail check.
2. **Talk First on Ambiguity:** If you ask a question or float an idea, the agent clarifies in plain English before running heavy changes.
3. **1-Line Friendly Coaching (Zero Gatekeeping):** Your conversation stays 100% plain English, while quietly teaching you the exact senior term in one natural sentence so you get sharper every day you ship.

---

## Contributing

Want to add a domain translation table (Audio Engineering, Security, Mobile Performance, Legal Ops, Filmmaking, Data Science)? Open a PR adding a clean `references/<domain>.md` table with real, non-fluff **Plain English → Senior Spec → Verification Check** rows.

## License

MIT — use it, fork it, ship with it.
