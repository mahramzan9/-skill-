# source-to-learning

Turn a source website, feed, author set, or institution stream into a real learning lesson instead of a shallow summary.

This skill is for cases where a normal "summarize this" prompt is not enough. It helps Codex:

- scan a broad source first
- filter by source credibility, material quality, and learning value
- derive the theme from the strongest materials
- teach the result as a structured lesson

It is designed for:

- arXiv and research paper streams
- finance and macro research sites
- industry lab blogs
- academic topic hubs
- think tank, analyst, and institutional sources

## What this skill does

Instead of outputting a digest or newsletter, it pushes Codex toward a lesson with:

- why this set of materials matters
- the central theme or question
- the core ideas explained clearly
- background knowledge the reader needs
- comparison across materials
- weaknesses, limits, and open questions
- what to read deeply, skim, or skip next

## Install

If you already have the built-in Codex skill installer, install this skill from GitHub:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo mahramzan9/-skill- \
  --path .
```

After installation, restart Codex so the new skill is discovered.

## Example prompts

- "Use source-to-learning on arXiv cs.AI from the last 7 days, focusing on AI agents and multimodal models."
- "Use source-to-learning on this finance research site and build me a weekly learning lesson, not a summary."
- "From this institution's research blog, find the most worthwhile materials and teach me the key ideas."
- "Use source-to-learning to turn this academic source into a study plan with background concepts and reading priorities."

## How it works

The skill follows this pipeline:

1. Lock the user's learning goal
2. Scan the source broadly
3. Filter through three gates:
   - source credibility
   - material quality
   - learning value
4. Select a small high-quality set
5. Derive the lesson theme from the selected materials
6. Teach the result as one structured lesson

## Repository layout

- `SKILL.md`: the main skill instructions
- `references/rubric.md`: the detailed filtering and teaching rubric

## Notes

- This skill is intentionally not limited to papers.
- It prefers fewer, stronger materials over broad coverage.
- If a source does not contain enough worthwhile material, the correct behavior is to say so directly instead of padding the lesson.
