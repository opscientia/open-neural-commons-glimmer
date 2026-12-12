# Open Neural Discovery Commons (`open-neural-commons-glimmer`)

Canonical [Glimmer](https://github.com/opscientia/glimmer) Research-Object Knowledge Base (RO-KB) indexing **163 DataLad-native BIDS and NWB datasets** (**11,121 subjects · 508,345 files · 61.75 TB**) across OpenNeuro, the DANDI Archive, ABIDE I, ADHD-200, and a Tier-A institutional enclave policy anchor — connected in a single spanning graph to the **OpSci × `human.tech` Autonomous Discovery Subproject** and **Papers 01–03**.

- **Interactive Graph Studio (192 Nodes · 767 Edges):** [https://glimmer.science/explore/open-neural-commons/graph.html](https://glimmer.science/explore/open-neural-commons/graph.html)
- **Open Brain Discovery Swarm & 39-Hub Minimum Graph:** [https://glimmer.science/swarm/](https://glimmer.science/swarm/)
- **Commons Workspace & Live MCP / `llms.txt`:** [https://glimmer.science/explore/open-neural-commons/](https://glimmer.science/explore/open-neural-commons/) · [llms.txt](https://glimmer.science/explore/open-neural-commons/llms.txt)

---

## Minimum Connecting Glimmer Graph (13 Entity Classes · Single Spanning Component)

Every entity class in the RO-KB — from stewardship organizations and archive standards through the 6 neurophysiology/MRI instrument hubs, cross-scale DataLad datasets, 3-vendor `run-record` executions, and SHA-256-grounded `finding` nodes to **Papers 01–03** — connects in one auditable graph (`7/7` `glimmer doctor --strict` invariants, `0` errors, `0` warnings):

```mermaid
flowchart LR
  subgraph Orgs["Organizations & Stewardship"]
    OPSCI["org-opsci\nOpscientia (OpSci)"]
    HT["org-human-tech\nhuman.tech (AEX + WaaP)"]
    PI["persona-shady-eldamaty\nLead Architect"]
    ON_ORG["org-openneuro\nOpenNeuro Archive"]
    DA_ORG["org-dandi-archive\nDANDI Archive"]
  end

  subgraph Programs["Glimmer v0.4 Programs"]
    COMMONS["program-open-neural-discovery-commons\n163 Archives · 11,121 Subjects · 61.75 TB"]
    SUB["program-glimmer-autonomous-discovery\nAutonomous Science Subproject"]
  end

  subgraph Standards["Standards & Archive Importers"]
    BIDS["standard-bids\nBIDS 1.9"]
    NWB["standard-nwb\nNWB 2.x"]
    M_ON["method-openneuro-bids-archive\n72 BIDS Datasets (40-char hexsha)"]
    M_DA["method-dandi-nwb-archive\n88 NWB Dandisets (0 B copied)"]
  end

  subgraph Modalities["6 Modality Instrument Hubs"]
    I_SPK["instrument-intracortical-spiking\nUtah Array · Neuropixels (55)"]
    I_MRI["instrument-mri-fmri\nWhole-Brain MRI/fMRI (54)"]
    I_MEG["instrument-scalp-meeg\nScalp EEG/MEG (24)"]
    I_IEEG["instrument-intracranial-ieeg\nECoG / sEEG / DBS (21)"]
    I_OPT["instrument-optical-neuro\n2p Calcium / Voltage (15)"]
    I_EPH["instrument-electrophysiology-general\nPatch / LFP (15)"]
  end

  subgraph Anchors["Flagship Cross-Scale & Clinical Datasets"]
    D623["dataset-dandi-000623\nHuman Single-Neuron Film"]
    DS4798["dataset-openneuro-ds004798\n3T fMRI Same Film"]
    DS3020["dataset-openneuro-ds003020\nHuth Narrative Speech fMRI"]
    D128["dataset-dandi-000128\nNLB Macaque Motor Spiking"]
    ABIDE["dataset-abide1-pcp-cc400\nABIDE I (N=871, 20 Sites)"]
    ADHD["dataset-adhd200-cpac-fmriprep\nADHD-200 (N=507)"]
    ADS_ANC["dataset-ads-enclave-policy-anchor\nTier-A IRB Custody Anchor"]
  end

  subgraph Science["3-Vendor Autonomous Discovery (204 Live Calls)"]
    CON["concept-epistemically-bounded-autonomous-discovery"]
    MBENCH["method-cross-vendor-autonomous-bench\nGemini 3 Flash · Claude Sonnet 5.5 · GPT-6 Astra"]
    EXP["experiment-epistemically-bounded-autonomous-discovery"]
    R14["run-autonomous-discovery-exp1-4\n84 Calls · SHA-256 Verified"]
    R5["run-autonomous-discovery-exp5-stress\n120 Adversarial Calls"]
    F14["finding-epistemically-bounded-autonomous-discovery\n100% Acc · 17.9x Compression · 0.16% FDR"]
    F5["finding-autonomous-discovery-breaking-points\n4 Empirical Failure Cliffs & 3-LLM Quorum"]
  end

  subgraph Papers["Glimmer Systems Preprint Series"]
    P1["pub-glimmer-01-kg-navigation\nPaper 01: KG Navigation"]
    P2["pub-glimmer-02-proactive-provenance\nPaper 02: Executable Run-Records"]
    P3["pub-glimmer-03-autonomous-discovery\nPaper 03: Federated Discovery & Cliffs"]
  end

  PI -->|affiliated-with| OPSCI
  PI -->|affiliated-with| HT
  PI -->|leads| COMMONS
  PI -->|leads| SUB
  OPSCI -->|funds| COMMONS
  HT -->|funds| SUB
  ON_ORG -->|funds| COMMONS
  DA_ORG -->|funds| COMMONS
  SUB -->|part-of| COMMONS

  BIDS --- M_ON
  NWB --- M_DA
  M_DA --> D623
  M_DA --> D128
  M_ON --> DS4798
  M_ON --> DS3020
  DS4798 -->|derives-from / same film| D623

  I_SPK --- D623
  I_SPK --- D128
  I_IEEG --- D623
  I_MRI --- DS4798
  I_MRI --- DS3020
  I_MRI --- ABIDE
  I_MRI --- ADHD
  I_MRI --- ADS_ANC
  I_MEG --- COMMONS
  I_OPT --- COMMONS
  I_EPH --- COMMONS

  D623 -->|realized-by| EXP
  DS4798 -->|realized-by| EXP
  DS3020 -->|realized-by| EXP
  D128 -->|realized-by| EXP
  ABIDE -->|consumes| R14
  ADHD -->|consumes| R14
  ADS_ANC -->|consumes| R14

  CON --- EXP
  MBENCH --> EXP
  EXP --> R14
  EXP --> R5
  R14 --> F14
  R5 --> F5
  F5 -->|extends| F14

  P2 -->|extends| P1
  P3 -->|extends| P2
  F14 -->|cites-finding| P3
  F5 -->|cites-finding| P3
```

---

## Inventory by Entity Type (`192` Nodes · `767` Edges)

| Glimmer Entity Type | Count | Role in the Graph |
|---|---:|---|
| `dataset` | **163** | 88 DANDI NWB dandisets + 72 OpenNeuro BIDS datasets (40-char DataLad `hexsha`) + ABIDE I + ADHD-200 + Tier-A enclave anchor (`61.75 TB`, `0` bytes copied) |
| `instrument` | **6** | Intracortical spiking (`55`), MRI/fMRI (`54`), Scalp EEG/MEG (`24`), Intracranial iEEG/sEEG (`21`), Optical (`15`), General Ephys (`15`) |
| `organization` | **4** | OpSci, `human.tech` (AEX + WaaP), OpenNeuro, DANDI Archive |
| `method` | **3** | OpenNeuro BIDS Archive, DANDI NWB Archive, Cross-Vendor Autonomous Benchmark |
| `publication` | **3** | Glimmer Systems Series: **Paper 01** (KG Navigation), **Paper 02** (Proactive Provenance), **Paper 03** (Federated Autonomous Discovery) |
| `program` | **2** | `program-open-neural-discovery-commons` (root) + `program-glimmer-autonomous-discovery` (`subproject`) |
| `run-record` | **2** | `run-autonomous-discovery-exp1-4` + `run-autonomous-discovery-exp5-stress` (7 live SHA-256 input/script/output pins) |
| `derivative` | **2** | Pinned JSON summaries (`autonomous_discovery_exp1_4_summary.json`, `autonomous_discovery_exp5_stress_limits.json`) |
| `finding` | **2** | Clean-regime multi-vendor gains (`Exp 1–4`) + Four empirical breaking points & ceilings (`Exp 5`) |
| `standard` | **2** | BIDS 1.9 & NWB 2.x |
| `concept` / `experiment` / `persona` | **3** | Core metascience hypothesis, master benchmark experiment, and lead researcher |

---

## Validate or Contribute Compute Locally

```bash
pip install "glimmer-rokb[datalad]==0.8.2"

# 1. Verify all 7 epistemic, cryptographic & PII invariants
glimmer sync research-program
glimmer doctor research-program --strict --check-analysis-coverage

# 2. Enroll an isolated --network=none container worker into the Open Brain Swarm
glimmer worker join --hub https://glimmer.science --waap 0xYOUR_WAAP_ADDRESS
glimmer worker daemon
```
