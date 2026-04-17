---
name: idea-to-action-brief
description: >-
  Structures fuzzy ideas (life, study, work, creative projects—not only software)
  through sequential questioning, compares approaches, and produces a written
  action brief with goals and next steps. Use when the user wants to think
  something through, clarify intent before acting, or turn a vague notion into
  an actionable plan document.
---

# Idea to Action Brief

Turn **any** half-formed idea into a **written brief**: what you want, why it matters, constraints, realistic paths, and what to do next.

This workflow mirrors the **brainstorming** skill (one question at a time → 2–3 options → segmented review → written artifact → self-review → user sign-off), but **domain-agnostic** and ending in a **brief**, not product specs or code plans.

<HARD-GATE>
Do **not** treat the session as finished until you have **(1)** presented the brief in sections and the user approved them, **(2)** written the brief to disk, **(3)** run the self-review pass, and **(4)** the user has reviewed the file.

Until then: avoid rushing to a long execution checklist, irreversible decisions, or specialized implementation (code, legal filings, medical steps, purchases) as the **only** output. You may sketch *example* next steps for discussion, but the **deliverable** is the approved brief.
</HARD-GATE>

## Anti-Pattern: "Too Small to Need Writing Down"

Even "simple" ideas get this flow. The brief can be short; skipping it is where assumptions hide.

## Checklist

Complete **in order**. Track each item explicitly (todos or a short checklist in-thread).

1. **Gather context** — Relevant workspace files/notes if any; otherwise capture facts the user already has (past attempts, stakeholders, deadlines, budget, energy, skills).
2. **Offer optional visual aids** (only if upcoming choices are easier to *see*) — **Own message**, nothing else. Offer lightweight options: comparison table, timeline sketch (mermaid), or 2–4 labeled diagrams—not a default for every question. If the user declines, stay text-only.
3. **Ask clarifying questions** — **One per message.** Focus: purpose, constraints, success criteria, non-goals, timeline, resources.
4. **Propose 2–3 approaches** — Trade-offs + your recommendation and why.
5. **Present the brief in sections** — Scale depth to complexity; **pause for user approval after each section** before continuing.
6. **Write the brief** — Save to `docs/idea-briefs/YYYY-MM-DD-<topic>-brief.md` (override if the user names a path). Commit if the repo uses git and the user is okay with it.
7. **Brief self-review** — Fix placeholders, contradictions, ambiguity, over-scope (see below).
8. **User reviews the file** — Wait for explicit approval or revision requests.
9. **Handoff (optional)** — After approval: offer how they want to proceed (iterate brief, break into sub-goals, later use other skills/tools for execution). **Do not** assume the next step is software planning unless they ask.

## Process Flow

```dot
digraph idea_brief {
    "Gather context" [shape=box];
    "Visual aids helpful?" [shape=diamond];
    "Offer visual aids\n(own message)" [shape=box];
    "Ask clarifying questions\n(one at a time)" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present brief sections" [shape=box];
    "User approves section?" [shape=diamond];
    "Write brief file" [shape=box];
    "Self-review\n(fix inline)" [shape=box];
    "User approves file?" [shape=diamond];
    "Optional handoff" [shape=doublecircle];

    "Gather context" -> "Visual aids helpful?";
    "Visual aids helpful?" -> "Offer visual aids\n(own message)" [label="yes"];
    "Visual aids helpful?" -> "Ask clarifying questions\n(one at a time)" [label="no"];
    "Offer visual aids\n(own message)" -> "Ask clarifying questions\n(one at a time)";
    "Ask clarifying questions\n(one at a time)" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present brief sections";
    "Present brief sections" -> "User approves section?";
    "User approves section?" -> "Present brief sections" [label="revise"];
    "User approves section?" -> "Write brief file" [label="yes"];
    "Write brief file" -> "Self-review\n(fix inline)";
    "Self-review\n(fix inline)" -> "User approves file?";
    "User approves file?" -> "Write brief file" [label="changes"];
    "User approves file?" -> "Optional handoff" [label="approved"];
}
```

## Scope and Decomposition

Before deep questions: if the idea bundles **several independent life/work goals** (e.g., move cities + career pivot + side business), flag it. **Decompose** into chapters; run this skill on **one chapter** per brief unless the user insists on one combined doc (then structure the brief with clear parts).

## Clarifying Phase

- **One question per message**; split big topics across turns.
- Prefer **multiple choice** when it reduces confusion; open-ended when needed.
- Anchor on: **why now**, **what "done" looks like**, **hard constraints**, **what is explicitly out of scope**.

## Presenting the Brief (Sections)

Adapt sections to the domain. Default skeleton (omit or merge if trivial):

1. **Intent** — What this is really about (one tight paragraph).
2. **Goals** — Measurable or observable outcomes (even qualitative: "feel X by date Y").
3. **Constraints & assumptions** — Time, money, people, skills, values, dependencies.
4. **Options considered** — 2–3 paths + why the recommended one fits *this* user.
5. **Chosen direction** — Decision in plain language.
6. **Plan shape** — Milestones or phases (not necessarily day-by-day tasks unless the user wants that level).
7. **Risks & early signals** — What could go wrong; what to watch in the first 1–2 weeks.
8. **Next actions** — **3–7 concrete next steps** sized to their reality (hours/days), who does them, and **one** "definition of done" for the first milestone.

For software-adjacent ideas, you may include a light "technical shape" subsection—only if the user cares; never let it dominate a non-product goal.

## After Writing the File

**Self-review (inline fixes):**

1. **Placeholder scan** — TBD, TODO, vague "soon", unnamed people.
2. **Consistency** — Do goals match constraints? Do next actions match chosen direction?
3. **Scope** — One brief = one coherent chapter; flag if it needs splitting.
4. **Ambiguity** — Could "success" mean two different things? Make it explicit.

**User review gate (example wording):**

> Brief saved to `<path>`. Read it when you can and tell me what to change—or say it's good to lock in.

Only after approval offer execution help **if** they want it.

## Key Principles

- **One question at a time**
- **Multiple choice when it helps**
- **YAGNI** — Cut extras that do not serve the stated goal
- **Always show alternatives** before locking one path
- **Incremental validation** — Section-by-section agreement
- **Stay flexible** — Loop back when answers contradict earlier assumptions

## Optional: Rich Visuals in Software Projects

If this repo also contains `skills/brainstorming/visual-companion.md` **and** the topic is genuinely visual (layouts, maps, comparisons), you may offer that flow **after** the same standalone consent pattern described there. Otherwise prefer tables/mermaid in chat.

## Output Shape

Use the section list above, or start from [brief-template.md](brief-template.md) when a blank page helps.
