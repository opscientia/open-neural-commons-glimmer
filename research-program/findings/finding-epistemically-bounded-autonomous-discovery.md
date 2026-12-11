---
id: finding-epistemically-bounded-autonomous-discovery
type: finding
name: Glimmer + DataLad + AEX Eliminates Cross-Vendor Drift, Context Bloat, and Autonomous
  p-Hacking
created: '2026-12-11T17:44:22Z'
modified: '2026-12-11T17:44:42Z'
based-on:
- derivative-autonomous-discovery-exp1-4
- experiment-epistemically-bounded-autonomous-discovery
edges:
- type: in-program
  target: program-open-neural-discovery-commons
- type: supports
  target: concept-epistemically-bounded-autonomous-discovery
- type: based-on
  target: derivative-autonomous-discovery-exp1-4
- type: based-on
  target: experiment-epistemically-bounded-autonomous-discovery
provenance-hash: f31c6296fb5726a9997fe64cacbe6c48c11442ce47c0ce1fe8f977b6b2a83c4c
interpretation: Across 84 live calls spanning Gemini 3 Flash, Claude Sonnet 4.6, and
  OpenAI Codex, Glimmer+DataLad+AEX achieved 100% task accuracy (18/18), 17.9x prompt
  compression, 12.3x lower dollar spend, 0.16% empirical FDR (vs 27.12% naive p-hacking),
  100% enclave/Byzantine enforcement, and 324 ms zero-download verification over 61.75
  TB.
status: verified
---

# Glimmer + DataLad + AEX Eliminates Cross-Vendor Drift, Context Bloat, and Autonomous p-Hacking

1. **Exp 1 (3-Arm Live Cross-Vendor Ablation, 54 calls across Gemini 3 Flash + Claude Sonnet 4.6 + OpenAI Codex):** Glimmer + DataLad + AEX reached **100.0% (18/18)** accuracy across all 3 model families (vs. 66.67% Raw Repo and 77.78% DataLad-Only), cutting prompt tokens by **17.9x** (617 vs. 11,045 tokens/call) and actual billed cost by **12.3x** ($0.0478 vs. $0.5900) with 100% DataLad replayability.
2. **Exp 2 (9-Round Cross-Vendor Relay & Cross-Model Review):** Flat O(1) handoff context (~551 tokens vs. 11,966 accumulating tokens; **20.65x** cumulative reduction), **0/9** zombie pilot leaks (vs. 3/9 unstructured), and **100.0% (6/6)** defect accuracy under cross-vendor review (`Model B != Model A`) vs. 83.3% ungrounded self-review.
3. **Exp 3 (500 Campaigns x 24 Hypotheses):** Cumulative BH-FDR + holdout firewall cut empirical False Discovery Rate from **27.12%** (naive p < 0.05 loop) to **0.16%** (**99.4%** out-of-sample replication, **100%** null preservation).
4. **Exp 4 (Federated Trust & 61.75 TB Zero-Download Annex Audit):** **100% (15/15)** Tier-A IRB enclave custody isolation, **100% (13/13)** corrupted volunteer worker detection, and **324.28 ms** zero-download `SHA256E` verification across all 163 datasets (**61.75 TB**, 0 bytes downloaded, **130,213x** faster than local NVMe re-hashing).
