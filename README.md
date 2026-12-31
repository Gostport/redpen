# redpen

A writing-editor skill for AI assistants, built from 20 classic writing
frameworks — Pixar's Story Rules, Ogilvy's Memo, Orwell's Six Rules, the
Pyramid Principle, the Army's BLUF, Amazon's Six-Page Memo, AIDA, PAS, and
more.

Most "personal editor" prompts dump all 20 frameworks on the model and say
"choose the most effective." That produces averaged, generic rewrites,
because the frameworks fight each other: BLUF says lead with the conclusion,
Sugarman says withhold; PAS says agitate the pain, Orwell says restrain.

redpen fixes that with decisions, not just knowledge:

- **A router.** Intent picks the framework deterministically:
  inform → BLUF, ask → Start With Your Ask, explain → Pyramid Principle,
  persuade → PAS/PASTOR, story → Pixar, headline → the 4 U's.
  Orwell + Zinsser run as a final pass on everything.
- **Precedence.** Clarity outranks persuasion unless you explicitly ask to
  sell. Known framework fights are resolved in advance, in writing.
- **Modes.** `polish` (rewrite only), `edit` (rewrite + what changed,
  default), `coach` (rewrite + changes + one lesson).
- **Voice anchors.** Slots for 3–5 samples of your own writing, so the
  editor matches your register instead of the frameworks' examples.
  Includes a banned AI-marker word list (delve, leverage, tapestry…).
- **Guardrails.** Never fabricate facts or numbers; missing facts are
  marked `[need: …]`, not invented.

## Layout

```
SKILL.md                  the skill: router, precedence, modes, voice
references/frameworks.md  the 20 frameworks, distilled to rules +
                          before/after examples (load only what's routed)
evals.md                  six test drafts with pass criteria
```

The split matters: the full framework text is ~7,000 words. Loading it
whole on every edit is expensive. SKILL.md is ~800 words; the reference
loads only the sections the router picks.

## Use

Explicit trigger only — it never edits a draft you merely shared:

- "redpen this: …" / "edit this: …" → rewrite + Changed list
- "polish this: …" → rewrite only
- "coach me on this: …" → rewrite + changes + one lesson

**Before first use, replace the voice anchors.** SKILL.md ships with
placeholder anchors (`[ANCHOR 1 — paste a sample of your writing here]`,
etc.). Paste 3–5 samples of your own writing — a post, an email, a blog
paragraph — in their place. The editor matches register, sentence length,
and humor level to those samples. Skip this step and you get the generic
voice description instead of yours, which is half the point of the skill.

## Evals

`evals.md` holds six drafts across intents with pass criteria: right
framework routed, precedence held, voice preserved, no fabrication, correct
output shape per mode. Fill in your preferred rewrites; they're the
regression test when you change the skill.

## Credit

Framework selection and before/after examples adapted from
[@WillStrategist](https://x.com/WillStrategist)'s "20 Writing Frameworks,
Each With a Before and After" (Dec 30, 2026). The frameworks themselves
belong to their authors: Pixar, Ogilvy, Stripe, Orwell, Minto, the US Army,
Paul Graham, Amazon, Hemingway, Sugarman, Basecamp, Zinsser, Google, and
others.

## Version

v0.2 — explicit trigger, edit default, persuasion explicit-only,
rewrite may exceed an underwritten draft.
