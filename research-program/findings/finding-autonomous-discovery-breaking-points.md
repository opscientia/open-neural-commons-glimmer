---
id: finding-autonomous-discovery-breaking-points
type: finding
name: Four Structural Breaking Points and Statistical Ceilings of Autonomous Graph
  Discovery
created: '2026-12-12T10:50:48Z'
modified: '2026-12-12T16:33:49Z'
status: verified
interpretation: 'Maps four concrete boundary conditions where autonomous graph discovery
  degrades below 100%: top-k global-cardinality limits (75.0%->87.5%), SHA-256-valid
  causal/leakage traps (25.0% crypto-only -> 91.67% single-LLM -> 100% 3-LLM quorum),
  alpha-wealth power decay (82.0%->25.9% at M=1,000), and cross-GPU tolerance blind
  zones (<1.2% rtol).'
based-on:
- derivative-autonomous-discovery-exp5-stress
- experiment-epistemically-bounded-autonomous-discovery
edges:
- type: in-program
  target: program-open-neural-discovery-commons
- type: extends
  target: finding-epistemically-bounded-autonomous-discovery
- type: addresses-concept
  target: concept-epistemically-bounded-autonomous-discovery
- type: based-on
  target: derivative-autonomous-discovery-exp5-stress
- type: based-on
  target: experiment-epistemically-bounded-autonomous-discovery
- type: in-program
  target: program-glimmer-autonomous-discovery
provenance-hash: 05eac012a21031fd21eff8841c15d51b6c1d1164501c97c537a3200f78912af9
---

# Four Structural Breaking Points and Statistical Ceilings of Autonomous Graph Discovery

1. **Uncurated Retrieval & Global-Cardinality Cliff (Exp 5A, 72 calls):** On an uncurated 206-node graph, lexical BM25 top-3 reaches only **75.0%** across all 3 vendors (0/3 catching a 3-hop zero-keyword method bugfix). Untyped 2-hop expansion stalls at **75.0%** due to background-concept distractor poisoning; typed 3-hop lineage traversal lifts accuracy to **87.5%** (3/3 catching the 3-hop bugfix) but hits a hard **87.5% ceiling** on global set-cardinality queries (0/3 counting all 31 mouse datasets without structured `glimmer query`).
2. **SHA-256-Valid Causal & Leakage Adversaries (Exp 5B, 48 calls):** Cryptographic `glimmer doctor` + `datalad rerun` catches **0% (0/6)** of within-code methodological/causal bugs (25.0% overall). Prose-only LLM review reaches **87.5%** (with **50.0%** false-positive rejections on valid pipelines); Glimmer pinned code + variable-DAG traces lift single-vendor accuracy to **91.67%** (specificity 66.67%) and a **3-vendor quorum** resolves orthogonal vendor blind spots to **100.0% (8/8)**.
3. **Alpha-Wealth Power Decay (Exp 5C, 800 campaigns/point):** Cumulative BH-FDR bounds empirical FDR <= **5.64%** from M=10 to M=1,000 hypotheses (where naive loops hit **91.7%** false discoveries), at the unavoidable statistical price of true-signal recall decaying from **82.0%** (M=10) to **25.9%** (M=1,000) at fixed sample size N.
4. **Stochastic GPU Tolerance Blind Zone & Sybil Collusion (Exp 5D):** Under 0.40% cross-GPU variance (1.2% Tier-3 `rtol`), subtle adversarial perturbations <= 0.8% evade `glimmer rerun` **76.2%--92.3%** of the time, and pure 2-of-2 volunteer verification suffers $f^2$ Sybil acceptance without trusted enclave spot-checks.
