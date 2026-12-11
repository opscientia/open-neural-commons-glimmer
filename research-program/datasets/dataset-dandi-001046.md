---
id: dataset-dandi-001046
type: dataset
name: 'FALCON Benchmark B1: zebra finch RA Neuropixels recordings during birdsong
  (DANDI:001046)'
created: '2026-12-11T17:04:35Z'
modified: '2026-12-11T17:04:35Z'
description: 'The B1 dataset contains unsorted spike times, audio recordings, and
  audio spectrograms from a zebra finch songbird during natural vocal behavior. Neural
  activity was recorded using Neuropixels probes from premotor and motor nuclei. We
  provide precomputed spectrograms for each session. The raw audio is also provided.
  In each datafile we provide the following as `acquisitions`: `tx` (threshold crossings
  at the full 30kHz resolution), `vocalizations` (the full sampling rate vocal recordings),
  `eva…'
modality: neurophysiology
access: open-public
datalad-superdataset: https://github.com/dandi/dandisets/001046.git
datalad-relative-path: dandisets/001046
data-remote:
- https://github.com/dandi/dandisets/001046.git
- https://dandiarchive.org/dandiset/001046/draft
data-provenance: https://dandiarchive.org/dandiset/001046/draft
data-liveness: remote-datalad
metrics:
  archive: dandi
  archive_id: DANDI:001046
  version: draft
  doi: https://dandiarchive.org/dandiset/001046/draft
  license: CC-BY-4.0
  custody_tier: open-public
  n_subjects: 3
  n_files: 9
  size_bytes: 1286915940
  species:
  - Taeniopygia guttata - Zebra finch
  modalities:
  - neurophysiology
edges:
- type: produced-by
  target: method-dandi-nwb-archive
- type: conforms-to
  target: standard-nwb
- type: acquired-with
  target: instrument-intracortical-spiking
cohort-n: 3
provenance-hash: 3d7005b25607feff5d37e0df5eb2cac9957184f018daf01e3e4119b7c4b4c39a
---

# FALCON Benchmark B1: zebra finch RA Neuropixels recordings during birdsong (DANDI:001046)

The B1 dataset contains unsorted spike times, audio recordings, and audio spectrograms from a zebra finch songbird during natural vocal behavior. Neural activity was recorded using Neuropixels probes from premotor and motor nuclei. We provide precomputed spectrograms for each session. The raw audio is also provided. In each datafile we provide the following as `acquisitions`: `tx` (threshold crossings at the full 30kHz resolution), `vocalizations` (the full sampling rate vocal recordings), `eva…

- **Canonical Archive:** `dandi` (`DANDI:001046`, v`draft`)
- **DOI / Provenance:** `https://dandiarchive.org/dandiset/001046/draft`
- **License:** `CC-BY-4.0` | **Custody Tier:** `open-public`
- **DataLad Clone URL:** `https://github.com/dandi/dandisets/001046.git`
- **Scale:** `3` subjects · `9` files · `1.2 GB` (zero-download annex pointer)
- **Species:** Taeniopygia guttata - Zebra finch
- **Modalities:** neurophysiology
