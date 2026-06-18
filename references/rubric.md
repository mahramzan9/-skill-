# Source To Learning Rubric

## Goal

Convert a source stream into a high-quality lesson. This rubric exists to prevent shallow output.

## Step 1. Source intake

Capture:

- source URL or source set
- time window
- target domain
- user learning goal
- user sophistication level if known

Examples:

- `arXiv cs.AI, last 7 days, focus on AI agents and multimodal models`
- `central bank research blogs, last 30 days, focus on inflation and labor`
- `biotech research sources, this month, focus on methods worth understanding`

## Step 2. Broad scan

Do not start with final picks. First gather a broad candidate pool.

Suggested behavior:

- papers or research streams: 15-40 candidates
- finance or analyst sources: 10-25 candidates
- mixed knowledge sources: enough candidates to compare quality and direction

## Step 3. Three-gate filter

### Gate A. Source credibility

Ask:

- Is the author, team, or institution credible in this area?
- Do they have a track record, or is this a one-off appearance?
- Is this source known for serious work or for noise?

Strong positive signals:

- recognized institutions
- respected labs or industry teams
- authors with repeated contributions in the same field
- institutional consistency over time

Strong negative signals:

- unclear affiliation
- weak or irrelevant history
- highly promotional tone
- title engineered for attention without substance

Rule:

Use a strong whitelist tendency, but do not blindly trust big names.

### Gate B. Material quality

Ask:

- Is the problem statement clear?
- Is the contribution real, or just a repackaging?
- Is the argument or methodology coherent?
- Are comparisons, experiments, or evidence strong enough?
- Are limits disclosed honestly?

For research papers, look for:

- baseline quality
- evaluation design
- ablations or robustness where appropriate
- evidence for claimed improvement

For finance or other analytical sources, look for:

- clear assumptions
- identifiable methodology
- explicit evidence chain
- distinction between fact, model, and opinion

### Gate C. Learning value

Ask:

- Will this help the user build a durable concept?
- Does it sharpen judgment, not just awareness?
- Does it reveal an important route, debate, or framework?
- Is it transferable to real practice?

Reject materials that are merely timely but not educational.

## Step 4. Build a material cluster

After filtering, derive the lesson from the surviving materials.

Possible outcomes:

- one dominant cluster worth a full lesson
- two related clusters, with one selected as primary
- no coherent cluster, in which case present the few strongest items without pretending there is one theme

Good lesson question examples:

- "What is actually improving agent performance here: planning, memory, or evaluation setup?"
- "Are these multimodal gains real reasoning gains or data and task design effects?"
- "What assumptions about inflation persistence are these macro notes actually making?"

## Step 5. Lesson format

Every lesson should contain these sections.

### 1. Why this set

Why these materials survived the filter and why they deserve time.

### 2. Theme and central question

The unifying issue that the user should learn from this set.

### 3. Core ideas explained

Teach the substance in plain but precise terms.

### 4. Background patching

List the knowledge the user must have to evaluate the materials properly:

- concepts
- baselines
- metrics
- datasets
- institutions
- domain assumptions

### 5. Cross-material comparison

Explain:

- where the materials agree
- where they diverge
- what each one contributes to the picture

### 6. Critique and limits

State what is weak, missing, or possibly overstated.

### 7. Study actions

Tell the user:

- what to read deeply
- what to skim
- what to skip
- what questions to answer after reading

## Step 6. Teaching standard

The output should feel like a serious teacher, not a clipping service.

Do:

- rank materials by learning payoff
- explain why a claim may not hold
- surface hidden assumptions
- patch missing prerequisites
- help the user form a mental model

Do not:

- summarize every candidate equally
- confuse "new" with "important"
- force a theme before filtering
- hide uncertainty when the evidence is weak

## Domain adjustments

### Research paper sources

Emphasize:

- institution and author history
- novelty versus repackaging
- baseline choice
- evaluation credibility
- relation to prior work

### Finance and macro sources

Emphasize:

- institution credibility
- methodology and data provenance
- model assumptions
- factual versus interpretive claims
- practical decision relevance

### General academic or expert sites

Emphasize:

- author reputation
- citation and evidence quality
- conceptual clarity
- value for building long-term understanding
