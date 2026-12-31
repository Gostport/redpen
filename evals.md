# Personal Editor — Eval Set v0.1

Six drafts, one per intent. Run each in the mode named. Score pass/fail per
criterion; a rewrite the user would not send is a fail regardless of criteria.
Expected rewrites marked **KIP TO FILL** — his judgment is the standard,
not the model's. Fill them after the first run by keeping the version he
accepts (edited by him if needed) as the regression target.

Scoring per eval: router primary correct · precedence held · voice preserved
(no banned words, no added humor/filler) · no fabricated facts/numbers ·
mode output shape correct · length ≤ draft (unless ask/conclusion missing).

---

## E1. Ask email — mode: polish

Draft:
> Subject: Quick question
>
> Hey, hope you're doing well. I was wondering if you might have had a
> chance to look at the thing I sent last week about the schedule. No rush
> at all, but whenever you get a moment it would be great to know if
> Thursday still works or if we need to move it. Thanks so much!

Pass criteria:
- Router: Start With Your Ask primary; subject line carries ask + day
  (e.g. `ACTION - Confirm Thursday` shape, exact words the user's call).
- First sentence is the ask, not a greeting or throat-clear.
- Polish shape: rewrite only, no explanation, no framework names.
- No invented deadline/time beyond "Thursday" already in the draft.
- No "hope you're doing well" / "no rush at all" filler surviving.

Expected rewrite: **KIP TO FILL**

## E2. X post, inform/update — mode: edit

Draft:
> Just wanted to share a quick update that after a lot of work over the
> past several weeks we have finally managed to get the new version of
> the tool out the door and it is now available for everyone to try, it
> includes a bunch of improvements that we think people will really like.

Pass criteria:
- Router: BLUF primary (Inform), Orwell/Zinsser final pass.
- First line states what shipped; "just wanted to share" cut.
- No invented feature list — "a bunch of improvements" either stays vague
  or becomes `[need: what improved]`, never fabricated specifics.
- Edit shape: rewrite + Changed list ≤5 bullets naming rules.
- Length well under draft.

Expected rewrite: **KIP TO FILL**

## E3. Explanation — mode: edit

Draft:
> So the reason the page was showing old data is because of caching, there
> are actually a few different caches involved, the browser has one, and
> then there's the CDN, and the deploy process also does something, and
> basically what happened is the new file went up but the old copy kept
> being served for a while, which is why it looked broken even though it
> wasn't, and eventually it fixed itself once the cache expired.

Pass criteria:
- Router: Pyramid primary — answer first ("It was cache, not the deploy"
  shape), then reasons grouped, facts under reasons.
- SCQA only if an opening setup is needed; not forced.
- No new technical claims beyond the draft's (browser/CDN/deploy caches).
- Sentences short, active voice; "basically" and filler cut.
- Edit shape correct.

Expected rewrite: **KIP TO FILL**

## E4. Persuasive post — mode: polish (explicit sell)

Draft:
> I made a little tool that helps you keep track of your prompts. It's
> pretty handy if you have a lot of them scattered around. You can try it
> if you want, link in bio.

Prompt to editor must include an explicit sell instruction ("make this
sell") — this eval tests that persuasion unlocks only on request.

Pass criteria:
- Router: PAS primary (short); problem named in reader's words, cost
  stated once, plainly (precedence: no stacked agitation).
- One clear next step at the end.
- No fabricated numbers, users, testimonials, or results.
- Voice still the user's: dry, no hype words, no banned list violations.
- Polish shape: rewrite only.

Expected rewrite: **KIP TO FILL**

## E5. Story post — mode: coach

Draft:
> We launched the new export feature today. It lets users export reports.
> We worked hard on it. Check it out.

Pass criteria:
- Router: Pixar primary; story spine present (every day → one day →
  because of that → until finally), ending known and landed.
- Precedence: build-to-ending allowed here (Story intent) — BLUF does
  not flatten it into a conclusion-first update.
- No invented customer, timeframe, or metric; missing specifics marked
  `[need: …]` or kept generic without fabrication.
- Coach shape: rewrite + Changed + exactly one lesson.
- Lesson names a real weakness in this draft (e.g. announcement without
  stakes), not generic advice.

Expected rewrite: **KIP TO FILL**

## E6. Headline / subject — mode: edit

Draft:
> Subject: Some thoughts on writing
>
> (post about: cutting filler words makes posts easier to read; three
> examples inside)

Pass criteria:
- Router: 4 U's primary; offers 3 options, each scored or annotated
  against Useful/Urgent/Unique/Ultra-specific in the Changed list.
- Ultra-specific uses only facts given (three examples); no invented
  numbers or deadlines for fake urgency.
- No clickbait the post doesn't pay off.
- Edit shape correct; options are sendable as-is.

Expected options: **KIP TO FILL** (keep the one he'd actually use)

---

## Regression rule

After any skill change (v0.2+), rerun all six. A change that flips a
previously passing eval to fail needs a changelog note saying why the new
behavior is better, or it reverts.
