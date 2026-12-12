---
type: dataset
created: '2026-12-11T17:04:55Z'
modified: '2026-12-12T16:33:49Z'
id: dataset-ads-enclave-policy-anchor
name: Adolescent Development Study (ADS) — Institutional Enclave Policy Anchor
description: 'Controlled-access longitudinal multimodal cohort (fMRI, 3-shell HARDI,
  0.70mm T1w/T2w myelin). Tier-A restricted-irb policy anchor: jobs targeting this
  node must route strictly to authorized institutional enclaves with zero egress.'
modality: fMRI, dMRI, sMRI
access: restricted-irb
cohort-n: 141
datalad-superdataset: https://github.com/hebbianloop/ads-glimmer-graph.git
datalad-relative-path: ads-enclave-restricted
data-remote:
- https://github.com/hebbianloop/ads-glimmer-graph.git
data-provenance: NIAAA-R01-AA019983
data-liveness: local-enclave
metrics:
  archive: ads-institutional
  custody_tier: restricted-irb
  n_subjects: 141
  species:
  - Homo sapiens
  modalities:
  - fMRI
  - dMRI
  - T1w/T2w Myelin
edges:
- type: produced-by
  target: method-openneuro-bids-archive
- type: conforms-to
  target: standard-bids
- type: acquired-with
  target: instrument-mri-fmri
- type: cross-project
  target: ads-glimmer-graph:dataset-ads-bids
provenance-hash: ecd7172bdb71074e131dad94dcf8c6f75fd2e4e2f726b716118acf3523919be0
---

# Adolescent Development Study (ADS) — Institutional Enclave Policy Anchor

Controlled-access longitudinal multimodal cohort (fMRI, 3-shell HARDI, 0.70mm T1w/T2w myelin). Tier-A restricted-irb policy anchor: jobs targeting this node must route strictly to authorized institutional enclaves with zero egress.

- **Custody Tier:** `restricted-irb`
