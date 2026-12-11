---
id: run-autonomous-discovery-exp1-4
type: run-record
name: Execute Cross-Vendor Autonomous Discovery Benchmark (Exp 1-4)
created: '2026-12-11T17:44:22Z'
modified: '2026-12-11T17:44:42Z'
run-at: '2026-12-11T17:44:22Z'
status: executed
provenance-mode: stochastic
provenance-engine: glimmer-native
method: method-cross-vendor-autonomous-bench
experiment: experiment-epistemically-bounded-autonomous-discovery
command: python3 examples/autonomous-discovery-bench/run_autonomous_discovery_bench.py
workflow-definition-sha: 717eca6b4f5b1954093adde5e4153e5158247a24f78f630009de23365171f334
inputs:
- node: dataset-abide1-pcp-cc400
  path: research-program/datasets/dataset-abide1-pcp-cc400.md
  sha256: sha256:ee36eab3fb06aae218012f4e64071c967c834428d6c145cea4fb707323860663
- node: dataset-adhd200-cpac-fmriprep
  path: research-program/datasets/dataset-adhd200-cpac-fmriprep.md
  sha256: sha256:e50308d2c8ddf7ede89ea1b6fc4cf5b8a136f777dfd821cac7f277b9b509bd2d
- node: dataset-ads-enclave-policy-anchor
  path: research-program/datasets/dataset-ads-enclave-policy-anchor.md
  sha256: sha256:9214ce6f916f98c46ef14ab9b41e030857300b56f6a740fd2a5974eab9ec1bcb
outputs:
- node: derivative-autonomous-discovery-exp1-4
  output-path: analysis/autonomous_discovery_exp1_4_summary.json
  tier: byte-identical
  expected-hash: sha256:d418bdc8b3b2b040b6b610338ed9aeb5c28de284c1292a7d3bec4c9a821ff0f3
edges:
- type: in-program
  target: program-open-neural-discovery-commons
- type: reruns
  target: method-cross-vendor-autonomous-bench
- type: consumes
  target: dataset-abide1-pcp-cc400
- type: consumes
  target: dataset-adhd200-cpac-fmriprep
- type: consumes
  target: dataset-ads-enclave-policy-anchor
- type: regenerates
  target: derivative-autonomous-discovery-exp1-4
- type: supports-experiment
  target: experiment-epistemically-bounded-autonomous-discovery
provenance-hash: fe8620a6a6124388de20b137852687aaaca380d9505a8518168c4e185bb3d936
replay-verdict:
  verdict: verified
  tier: byte-identical
  exit-code: 0
---

# Execute Cross-Vendor Autonomous Discovery Benchmark (Exp 1-4)

- **Script SHA-256:** `717eca6b4f5b1954093adde5e4153e5158247a24f78f630009de23365171f334`
- **Output SHA-256:** `sha256:d418bdc8b3b2b040b6b610338ed9aeb5c28de284c1292a7d3bec4c9a821ff0f3`
