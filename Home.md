
# My Journey

## Where it started

I work in manufacturing — plastic injection molding specifically.

The data was there. The machines, the orders, the specs — all of it existed.
But planning was still done mostly by experience, and there was no system to turn that information into clearer decisions.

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

| Competition       | Topic                                   |
| ----------------- | --------------------------------------- |
| Kalapa 2023       | Vietnamese Medical Question Answering   |
| Kalapa 2023       | Vietnamese Handwritten Text Recognition |
| AngleHack 2024    | Image Analysis Tool for Heineken        |
| AI Challenge 2024 | [**FrameFinderLE - Event Search in Videos**](https://github.com/ThuyHaLE/FrameFinderLE)|

Competing taught me how to scope problems quickly and deliver workable solutions under pressure.

This period shifted my focus from building tools to understanding how decisions could be modeled.

---

## Step 3 — Realizing coordination matters more than prediction

After going deep into individual ML techniques, I kept running into the same wall:

A single model isn't a system.
Knowing *what will happen* doesn't tell you *what to do next*.

The planning problem needed something different — multiple components working together, passing context, and making decisions that combine into a coherent plan.

That’s when workflow orchestration and multi-agent design started making sense to me.

---

## Step 4 — Coming back to the original problem

With a different mental model, I rebuilt the planning system from scratch.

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

