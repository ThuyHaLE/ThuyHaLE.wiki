
# My Journey

## Where it started

I work in manufacturing — plastic injection molding specifically.

The data existed: machines, orders, specs. But it was scattered and not structured for decisions, and planning was still done mostly by experience.

That gap is what started everything.

---

## Step 1 — Excel, then a small planning tool

My first attempt was simply organizing information in Excel.
It helped, but updating it was manual and it couldn't really *reason* — only display.

So I built a small rule-based Python tool to support order distribution across machines:
match molds to machines, estimate lead time, and flag conflicts.

It worked — but had clear limits.
It couldn't adapt, and extending it meant manually rewriting rules.

→ [Production Planning Support System (v1)](https://github.com/ThuyHaLE/Recommender_system)

---

## Step 2 — Going deeper to find better tools

I knew what I wanted the system to do. I didn't yet have the skills to get there.

So I spent time studying data science, machine learning, computer vision, and NLP.

These are working notebooks from when I was actively learning — covering the techniques that later fed into my projects.

Not polished tutorials. Just real notes from the process.

- **Problem 1**: [Prediction](https://github.com/ThuyHaLE/My-notes-projects-competions/tree/main/Problem1_Prediction)
- **Problem 2**: [Digital Image Processing](https://github.com/ThuyHaLE/My-notes-projects-competions/tree/main/Problem2_Digital-Image-Processing)
- **Problem 3**: [Natural Language Processing](https://github.com/ThuyHaLE/ThuyHaLE/wiki/Natural-Language-Processing-(in-a-Big-Picture))
- **Problem 4**: [Data Analysis and Visualization](https://github.com/ThuyHaLE/My-notes-projects-competions/tree/main/Problem4_Data-Analysis-Visualization)

To apply what I was learning, I also joined competitions — mostly because they forced me to work on real problems under real constraints.

| Year | Competition | Topic |
|------|-------------|-------|
| 2023 | Kalapa | Vietnamese Medical Question Answering |
| 2023 | Kalapa | Vietnamese Handwritten Text Recognition |
| 2024 | AngleHack | Image Analysis Tool for Heineken |
| 2024 | AI Challenge | [**FrameFinderLE - Event Search in Videos**](https://github.com/ThuyHaLE/SceneSeek)¹ |
| 2026 | LotusHack | [**Bailout – Production Scheduling Assistant**](https://github.com/ThuyHaLE/Bailout)² |
| 2026 | WiDS Datathon | [**FRAS — Fire Risk Assessment System**](https://github.com/ThuyHaLE/FRAS) |
| 2026 | AI Challenge | [**SceneSeek - Interactive Video Retrieval System**](https://github.com/ThuyHaLE/SceneSeek) |

¹ *This repo was renamed and further developed into **SceneSeek** (see the 2026 entry above) — these two entries refer to the same repository, not two separate projects.*

² *Bailout is a standalone idea built for a 48-hour hackathon, using simplified data. It targets the same domain as OptiMoldIQ (Step 4) and could be added on to it later, but that would need further development.*

*Timeline note: the 2023-2024 competitions came before OptiMoldIQ (Step 4, 2025). The 2026 entries came after it, as a way to test the same ideas, like keeping decision logic separate from explanation, on new problems.*

Competing taught me how to scope problems quickly and deliver workable solutions under pressure.

This period shifted my focus from building tools to understanding how decisions could be modeled.

<details>
<summary>Competition Details</summary>

### Bailout – Production Scheduling Assistant

**Problem:** Small factories often depend on a single coordinator who holds all scheduling logic in their head. When that person is absent, production stops — not from lack of data, but because experience was never encoded into a reusable form.

**Approach:** Built a two-layer system: a deterministic recommendation engine (weighted capacity matrix with time decay, mold-machine matching, cross-machine deduplication) paired with an LLM used strictly as a translator — explaining outputs in plain language without touching the decision logic. All ranking runs in code; the LLM only makes results readable to non-technical staff. A validation layer checks every LLM response against ground truth before it reaches the user.

**Key takeaway:** The boundary between "what the system decides" and "what the LLM explains" is what makes the system trustworthy enough to use in production. Complex scheduling doesn't require complex AI — it requires a well-structured data pipeline and a clear separation of responsibilities.

**Result:** Ranked #79 of 197 teams (63.3/100 normalized score), competing solo

---

### FRAS – Fire Risk Assessment System

**Problem:** Survival analysis task — predict the probability that a wildfire will reach within 5 km of an evacuation zone within 12 / 24 / 48 / 72 hours, using only data from the first 5 hours after ignition.

**Approach:** 
The core challenge was preventing the model from learning the wrong thing — not architecture or tuning. EDA revealed that the strongest raw predictor (`dist_min_ci_0_5h`) and several top features were actually data quality proxies (observation density, perimeter count), not fire behavior signals. Left unchecked, models would learn "well-observed close fires are dangerous" rather than actual fire spread physics.

To address this: removed the raw distance feature from model input, then synthesized compound features encoding ETA estimates, directional threat, growth-distance interactions, and data quality weights. Used permutation-based feature selection independently per model. Ensemble of four survival models (RSF, GradientBoosting, Coxnet, CGB) with weight optimization and post-hoc temperature scaling per horizon.

Beyond the model, built an interactive React dashboard layering 13 interpretable alarm signals on top of raw probabilities — so emergency managers understand *why* a fire is risky, not just *how likely* it is.

**Result:** Public LB 0.96253 · Private LB 0.95847 (competing solo)

Hybrid Score: 0.3 × C-index + 0.7 × Brier

**Key takeaway:** A feature engineering pipeline that encodes domain physics beats a stronger model trained on the raw signal — but only if you first recognize what the model is actually learning and deliberately remove the shortcut.

</details>

---

## Step 3 — Realizing coordination matters more than prediction

After going deep into individual ML techniques, I kept running into the same wall:

A single model isn't a system.
Knowing *what will happen* doesn't tell you *what to do next*.

The planning problem needed something different — multiple components working together, passing context, and making decisions that combine into a coherent plan.

That’s when workflow orchestration and multi-agent design started making sense to me.

---

## Step 4 — Coming back to the original problem (2025)

With a different mental model, I rebuilt the planning system from scratch, **including preparing the data it runs on**.

This time with real architecture:
each module handles one responsibility,
modules are composed into workflows,
and everything is observable — you can see what ran, what failed, and why.

→ [OptiMoldIQ](https://github.com/ThuyHaLE/OptiMoldIQ)

The system has evolved through five milestones — from a core data pipeline to a browser-based control panel that non-technical users can operate without touching code.

---

## Key Takeaways

A few things I'd tell myself at Step 1:

**Build first, understand later.**
The clunky rule-based tool revealed the real requirements. Reading alone wouldn’t have.

**The hard part is usually coordination.**
Most real problems aren't about a more accurate model — they're about how information flows and how decisions connect.

**Domain knowledge is a real advantage.**
The system is designed the way it is *because* it reflects real manufacturing constraints.
That specificity isn't a limitation — it's what makes it useful.