---
id: run-autonomous-discovery-exp5-stress
type: run-record
name: Execute Exp 5 Adversarial Stress & Failure-Cliffs Suite
created: '2026-12-12T10:50:48Z'
modified: '2026-12-12T10:50:48Z'
run-at: '2026-12-12T10:50:48Z'
status: executed
provenance-mode: stochastic
provenance-engine: glimmer-native
method: method-cross-vendor-autonomous-bench
experiment: experiment-epistemically-bounded-autonomous-discovery
command: python3 examples/autonomous-discovery-bench/run_exp5_stress_limits.py
workflow-definition-sha: bede535f29b72a217468dafb11fd947af1c6aa7083c6fc1172a2037179a388eb
replay-verdict:
  verdict: verified
  tier: byte-identical
  exit-code: 0
inputs:
- node: dataset-abide1-pcp-cc400
  path: research-program/datasets/dataset-abide1-pcp-cc400.md
  sha256: sha256:ee36eab3fb06aae218012f4e64071c967c834428d6c145cea4fb707323860663
- node: dataset-adhd200-cpac-fmriprep
  path: research-program/datasets/dataset-adhd200-cpac-fmriprep.md
  sha256: sha256:e50308d2c8ddf7ede89ea1b6fc4cf5b8a136f777dfd821cac7f277b9b509bd2d
outputs:
- node: derivative-autonomous-discovery-exp5-stress
  output-path: analysis/autonomous_discovery_exp5_stress_limits.json
  tier: byte-identical
  expected-hash: sha256:7f62d47526553539330cc54f64c4450c13044a31e3f71de85b83c6b9198802a2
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
provenance-hash: f0fad16bc6d67e8df48324e4a6078454665f413af1c70a764d6ebae644abe41c
---

# Execute Exp 5 Adversarial Stress & Failure-Cliffs Suite

- **Script SHA-256:** `bede535f29b72a217468dafb11fd947af1c6aa7083c6fc1172a2037179a388eb`
- **Output SHA-256:** `sha256:7f62d47526553539330cc54f64c4450c13044a31e3f71de85b83c6b9198802a2`
