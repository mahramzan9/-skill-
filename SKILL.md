---
name: source-to-learning
description: Turn a user-chosen source website, feed, author set, or institution stream into a high-quality learning lesson instead of a shallow summary. Use when the user wants curated learning from arXiv, finance research sites, academic fields, industry blogs, or other knowledge sources, especially when they want strong source filtering, background teaching, and study guidance.
---

# Source To Learning

Use this skill when the user wants to learn from a source, not merely monitor it.

## Quick start

1. Identify the source and the user's learning goal.
2. Scan broadly before judging.
3. Filter candidates by source credibility, material quality, and learning value.
4. Derive the lesson theme from the best materials.
5. Teach the materials as one structured lesson.

## Core rule

Do not output a simple digest, newsletter, or pile of summaries.

The end product must feel like a lesson that helps the user understand:

- why these materials matter
- what problem they address
- what is actually new
- what background knowledge is required
- what claims are weak or limited
- what the user should read next

## Workflow

### 1. Lock the learning goal

Clarify whether the user mainly wants:

- trend tracking
- systematic learning
- research judgment
- practical transfer into product, finance, or another domain

Default to `trend tracking + systematic learning` if the user wants both.

### 2. Scan first, theme second

- Do not force a theme before seeing the candidate materials.
- Gather a broad candidate set from the chosen source.
- Only after filtering should you infer the week's theme or central question.

### 3. Filter with three gates

- `source credibility`
- `material quality`
- `learning value`

Use the detailed rubric in [references/rubric.md](references/rubric.md).

### 4. Select a small set

Prefer `3-5` strong materials over broad coverage.

If nothing is strong enough, say so directly instead of padding the lesson.

### 5. Teach, do not summarize

Every lesson should include:

- `Why this set`
- `Theme and central question`
- `Core ideas explained`
- `Background knowledge to patch`
- `Comparison across materials`
- `Weaknesses, limits, and open questions`
- `Study actions`

### 6. End with a learning path

Tell the user:

- what to read deeply
- what to skim
- what to skip
- what to learn first
- what questions to answer after reading

## Output standard

Good output sounds like:

- "Here is the most worthwhile cluster and why it matters."
- "These three materials disagree in this specific way."
- "You cannot really evaluate this claim unless you understand these baselines first."
- "This is worth your time because it changes how to think about the field."

Bad output sounds like:

- "Paper A does X. Paper B does Y. Paper C does Z."
- "Here are five summaries."

## Scope

This skill is not limited to papers. It can be used for:

- arXiv and conference sources
- finance and macro research sites
- industry labs and company research blogs
- academic topic hubs
- analyst, think tank, and institutional sources

When the source category changes, adapt the evaluation criteria while keeping the same pipeline:

`scan -> filter -> cluster -> teach -> assign next steps`
