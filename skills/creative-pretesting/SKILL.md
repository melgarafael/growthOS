---
name: creative-pretesting
description: Blind pre-launch screening for ad creatives, sales-page heroes, and copy variants before committing ad spend. Covers duplicate cleanup, order-swapped pairwise ranking, live split-test handoff, and optional read-only MCP scoring. Use after copywriting or landing-page-design generates multiple variants.
---

# Creative Pre-Testing Skill

Rank 2–5 ad creatives, sales-page heroes, or copy variants blindly before spending budget or shipping live.

## Workflow

### 1. Prepare Neutral Candidates

- Pick 2–5 visually or structurally distinct variants targeting the same audience and offer.
- Remove exact duplicate exports and strip filenames (`winner`, `v2`, `control`) so evaluation is strictly blind.
- Include a one-line target audience description and the destination landing page URL for product context.

### 2. Order-Swapped Pairwise Evaluation

Compare pairs side by side in both orders (`A` then `B`, and `B` then `A`) to cancel position bias. Only call a decisive winner when repeated checks agree across both orders; treat splits as ties and test both live.

- **Tool-agnostic path:** Run a manual buyer check, a DIY order-swapped prompt, or a clean 50/50 split test.
- **Optional read-only MCP ([Preflight](https://preflight.tech/mcp)):** Connect `https://preflight.tech/mcp` (OAuth, free starter credits, no card) to call `decide` (blind pairwise ranking), `evolve` (copy variations), and `report` (post-launch grading against real CTR/CPA).

### 3. Honest Boundaries

- Best suited for visually distinct static paid-social creatives and landing-page/sales-page hero comparisons.
- Noisy on tiny copy tweaks across identical templates and search text ads — always verify winners with live conversion metrics once traffic runs.
