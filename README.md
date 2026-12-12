# Open Neural Discovery Commons (`open-neural-commons-glimmer`)

Canonical [Glimmer](https://github.com/opscientia/glimmer) Research-Object Knowledge Base (RO-KB) indexing **163 DataLad-native BIDS and NWB datasets** (**11,121 subjects · 508,345 files · 61.75 TB**) across OpenNeuro, the DANDI Archive, ABIDE I, ADHD-200, and a Tier-A institutional enclave policy anchor — seeded and cryptographically verified with **0 bytes of raw binary data materialized locally**.

## Program & Subproject Architecture (Glimmer v0.4+)

- **Root Initiative (`program-open-neural-discovery-commons`):** 163 canonical `dataset` sidecars (88 DANDI NWB dandisets + 72 OpenNeuro BIDS datasets pinned to 40-char upstream DataLad `hexsha` commits + ABIDE I + ADHD-200 + Tier-A enclave policy anchor), 6 neurophysiology/neuroimaging `instrument` classes, and BIDS/NWB `standard` nodes.
- **Autonomous Science Subproject (`program-glimmer-autonomous-discovery`, `part-of -> program-open-neural-discovery-commons`):** Houses the multi-vendor autonomous discovery benchmark (`Exp 1–4` clean-regime evaluation + `Exp 5` adversarial failure-cliff stress suite across Google `gemini-3-flash-preview`, Anthropic `claude-sonnet-5-5`, and OpenAI `gpt-6-astra`) and **Paper 03** (`pub-glimmer-03-autonomous-discovery`, extending Papers 01 and 02).
- **Cross-Project Federation (`cross-project` edges):**
  - `opscientia-glimmer:glimmer-rokb` & `opscientia-glimmer:paper-03-autonomous-discovery` ([opscientia/glimmer](https://github.com/opscientia/glimmer))
  - `ads-glimmer-graph:program-ads` & `ads-glimmer-graph:dataset-ads-bids` (Tier-A `restricted-irb` institutional enclave custody anchor)

## Validate Locally

```bash
pip install "glimmer-rokb[datalad]"
glimmer sync research-program
glimmer doctor research-program --strict --check-analysis-coverage
```

Current status: **`187` typed nodes · `741` compiled edges · `7` live SHA-256 pins verified · `7/7` invariants passed (`0` errors, `0` warnings)**.
