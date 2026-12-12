---
id: run-autonomous-discovery-exp5-stress
type: run-record
name: Execute Exp 5 Adversarial Stress & Failure-Cliffs Suite
created: '2026-12-12T10:50:48Z'
modified: '2026-12-12T16:33:49Z'
run-at: '2026-12-12T10:50:48Z'
status: executed
provenance-mode: stochastic
provenance-engine: glimmer-native
method: method-cross-vendor-autonomous-bench
experiment: experiment-epistemically-bounded-autonomous-discovery
command: python3 examples/autonomous-discovery-bench/run_exp5_stress_limits.py
workflow-definition-sha: f3e7468055ef97164084457de2e5159ec594c7339a07b6bcf9083acf99d30928
replay-verdict:
  verdict: verified
  tier: byte-identical
  exit-code: 0
inputs:
- node: dataset-abide1-pcp-cc400
  path: research-program/datasets/dataset-abide1-pcp-cc400.md
  sha256: sha256:863074c755a1e1e3ed5bcc0267767916bac84aa4f9c04e841c0ac70d4f30c81f
- node: dataset-adhd200-cpac-fmriprep
  path: research-program/datasets/dataset-adhd200-cpac-fmriprep.md
  sha256: sha256:bf46c0f030dd7f83adf5072fba6db7cdd33bf1aaa3576df9d8bbec8b27f72b97
outputs:
- node: derivative-autonomous-discovery-exp5-stress
  output-path: analysis/autonomous_discovery_exp5_stress_limits.json
  tier: byte-identical
  expected-hash: sha256:11e3717cb40ed0a6b980c9bbb6e8fba929a15558bbcfadab6830790d0f61d254
edges:
- type: in-program
  target: program-open-neural-discovery-commons
- type: reruns
  target: method-cross-vendor-autonomous-bench
- type: consumes
  target: dataset-abide1-pcp-cc400
- type: consumes
  target: dataset-adhd200-cpac-fmriprep
- type: regenerates
  target: derivative-autonomous-discovery-exp5-stress
- type: supports-experiment
  target: experiment-epistemically-bounded-autonomous-discovery
- type: in-program
  target: program-glimmer-autonomous-discovery
provenance-hash: c064721e52e47f854161b539206ea35cbd38d1540daa1769ff813decbd200c4f
---

# Execute Exp 5 Adversarial Stress & Failure-Cliffs Suite

- **Script SHA-256:** `f3e7468055ef97164084457de2e5159ec594c7339a07b6bcf9083acf99d30928`
- **Output SHA-256:** `sha256:11e3717cb40ed0a6b980c9bbb6e8fba929a15558bbcfadab6830790d0f61d254`
