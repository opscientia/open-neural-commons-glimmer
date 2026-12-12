---
id: method-cross-vendor-autonomous-bench
type: method
name: Cross-Vendor Autonomous Discovery Benchmark Harness (Exp 1-4)
created: '2026-12-11T17:44:22Z'
modified: '2026-12-12T16:33:49Z'
tool: python3
version: 1.0.0
workflow-definition-sha: 717eca6b4f5b1954093adde5e4153e5158247a24f78f630009de23365171f334
edges:
- type: in-program
  target: program-open-neural-discovery-commons
- type: in-program
  target: program-glimmer-autonomous-discovery
- type: cross-project
  target: opscientia-glimmer:examples-autonomous-discovery-bench
provenance-hash: c3d0da6a1910d40ea991be8141d9dbbd9d13f85097dabc2acf0937465e4bc477
---

# Cross-Vendor Autonomous Discovery Benchmark Harness (Exp 1-4)

84 live frontier LLM calls across Google Gemini 3 Flash (`gemini-3-flash-preview` via TAP) (human.tech TAP), Anthropic Claude Sonnet 5.5 (`claude-sonnet-5-5` via Claude Code CLI), and OpenAI GPT-6 Astra (`gpt-6-astra` via OpenAI Codex CLI), plus 500-campaign Monte Carlo FDR study and 61.75 TB zero-download SHA256E verification.
