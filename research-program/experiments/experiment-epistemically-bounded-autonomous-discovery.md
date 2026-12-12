---
id: experiment-epistemically-bounded-autonomous-discovery
type: experiment
name: Cross-Vendor Autonomous Discovery Evaluation (Exp 1-4)
created: '2026-12-11T17:44:22Z'
modified: '2026-12-12T18:06:54Z'
status: executed
edges:
- type: in-program
  target: program-open-neural-discovery-commons
- type: addresses-concept
  target: concept-epistemically-bounded-autonomous-discovery
- type: analyzed-by
  target: method-cross-vendor-autonomous-bench
- type: in-program
  target: program-glimmer-autonomous-discovery
- type: cross-project
  target: opscientia-glimmer:examples-autonomous-discovery-bench
- type: realized-by
  target: dataset-dandi-000623
- type: realized-by
  target: dataset-openneuro-ds004798
- type: realized-by
  target: dataset-openneuro-ds003020
- type: realized-by
  target: dataset-dandi-000128
- type: realized-by
  target: dataset-abide1-pcp-cc400
- type: realized-by
  target: dataset-adhd200-cpac-fmriprep
- type: realized-by
  target: dataset-ads-enclave-policy-anchor
- type: cited-in
  target: pub-glimmer-03-autonomous-discovery
provenance-hash: 23609d298ae2577ae305dad81cdd753daa8ae98aa1c39b1a5af413cd40dd6160
---

# Cross-Vendor Autonomous Discovery Evaluation (Exp 1-4)

Evaluates Raw Repo vs DataLad-Only vs Glimmer+DataLad+AEX across Gemini 3 Flash (`gemini-3-flash-preview` via TAP), Claude Sonnet 5.5 (`claude-sonnet-5-5` via Claude Code CLI), and OpenAI GPT-6 Astra (`gpt-6-astra` via OpenAI Codex CLI).
