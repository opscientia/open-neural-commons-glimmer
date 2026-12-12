---
id: run-autonomous-discovery-exp1-4
type: run-record
name: Execute Cross-Vendor Autonomous Discovery Benchmark (Exp 1-4)
created: '2026-12-11T17:44:22Z'
modified: '2026-12-12T16:33:49Z'
run-at: '2026-12-11T17:44:22Z'
status: executed
provenance-mode: stochastic
provenance-engine: glimmer-native
method: method-cross-vendor-autonomous-bench
experiment: experiment-epistemically-bounded-autonomous-discovery
command: python3 examples/autonomous-discovery-bench/run_autonomous_discovery_bench.py
workflow-definition-sha: bd4c78b7712dd196605a28c7d18a2572b0d8fb6268a9a8be2de6d5985b62b480
inputs:
- node: dataset-abide1-pcp-cc400
  path: research-program/datasets/dataset-abide1-pcp-cc400.md
  sha256: sha256:863074c755a1e1e3ed5bcc0267767916bac84aa4f9c04e841c0ac70d4f30c81f
- node: dataset-adhd200-cpac-fmriprep
  path: research-program/datasets/dataset-adhd200-cpac-fmriprep.md
  sha256: sha256:bf46c0f030dd7f83adf5072fba6db7cdd33bf1aaa3576df9d8bbec8b27f72b97
- node: dataset-ads-enclave-policy-anchor
  path: research-program/datasets/dataset-ads-enclave-policy-anchor.md
  sha256: sha256:f0505fd56f9ba7deb6b5ecfdb8561e11d32de01093cd48f13897518b04b33607
outputs:
- node: derivative-autonomous-discovery-exp1-4
  output-path: analysis/autonomous_discovery_exp1_4_summary.json
  tier: byte-identical
  expected-hash: sha256:8b1baf20a4b47cfc79d577c7794f3f18aa4631862e554a22183d9e1211e65949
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
- type: in-program
  target: program-glimmer-autonomous-discovery
provenance-hash: bb31eb583cf70f1baae121b65d6a1d8ebd1b60e615bf2ddb96a3af7f463c0ff1
replay-verdict:
  verdict: verified
  tier: byte-identical
  exit-code: 0
---

# Execute Cross-Vendor Autonomous Discovery Benchmark (Exp 1-4)

- **Script SHA-256:** `bd4c78b7712dd196605a28c7d18a2572b0d8fb6268a9a8be2de6d5985b62b480`
- **Output SHA-256:** `sha256:8b1baf20a4b47cfc79d577c7794f3f18aa4631862e554a22183d9e1211e65949`
