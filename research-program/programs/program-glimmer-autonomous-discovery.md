---
id: program-glimmer-autonomous-discovery
type: program
name: Epistemically Bounded Autonomous Discovery Subproject
created: '2026-12-12T16:33:49Z'
modified: '2026-12-12T18:06:54Z'
program-kind: subproject
status: active
edges:
- type: part-of
  target: program-open-neural-discovery-commons
- type: includes-experiment
  target: experiment-epistemically-bounded-autonomous-discovery
- type: addresses-concept
  target: concept-epistemically-bounded-autonomous-discovery
- type: cited-in
  target: pub-glimmer-03-autonomous-discovery
- type: cross-project
  target: opscientia-glimmer:glimmer-rokb
- type: cross-project
  target: ads-glimmer-graph:program-ads
- type: led-by
  target: persona-shady-eldamaty
- type: funded-by
  target: org-opsci
- type: funded-by
  target: org-human-tech
provenance-hash: 6849154ddfb9831fa03487eb0bde27c33dab9f28447e875b148d35aec63ad142
---

# Epistemically Bounded Autonomous Discovery Subproject

Metascience and systems evaluation subproject nested inside the **Open Neural Discovery Commons** (`program-open-neural-discovery-commons`) and cross-linked to the core **`opscientia/glimmer`** (`glimmer-rokb`) repository (`papers/03-autonomous-discovery`) and Tier-A institutional study graphs (`ads-glimmer-graph`).

Evaluates frontier-model-agnostic autonomous research loops across **Google `gemini-3-flash-preview`** (via `human.tech` TAP REST forwarder), **Anthropic `claude-sonnet-5-5`** (via headless `Claude Code CLI 2.1.337`), and **OpenAI `gpt-6-astra`** (via headless `OpenAI Codex CLI 0.167.2`), covering both clean-regime gains (Exp 1–4) and adversarial breaking points (Exp 5).
