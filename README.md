# When Attention Doesn't Help: Graph Re-scoring for Crowded-Scene Detection

Crowded scenes are hard for object detectors: people overlap, hide each other, and a detector that looks at each candidate box alone misses context from its neighbours. A natural fix is to re-score detections with a graph model, letting candidates exchange information — and a natural first choice is attention, so the model learns which neighbours matter.

This project tests that assumption on the CrowdHuman dataset. The more complex, fashionable mechanism did not win.

## Results so far

| Approach | Score |
| --- | --- |
| Detector only (baseline) | 73.4% |
| Graph re-scoring with GAT (attention) | 85.0% |
| Graph re-scoring with GraphSAGE | **85.9%** |

Graph re-scoring lifts performance substantially over the detector-only baseline, but simpler neighbourhood aggregation (GraphSAGE) beat attention (GAT) — possibly because detections in crowded scenes are noisy, and attention has less clean signal to work with.

## What this project covers

- Building a graph from detector output in crowded scenes
- Re-scoring detections with GraphSAGE versus GAT
- Evaluating the models fairly against a detector-only baseline
- Failure cases in dense crowds, and what these numbers do and do not prove

## Method at a glance

A lightweight YOLOv8n detector trained on CrowdHuman produces candidate detections. A scene graph is built from those detections — one node per box, 11 features per node, k-NN edges (k = 8) by box-centre distance — and a graph re-scoring head (GraphSAGE or GAT, 2-layer message passing) refines each detection's confidence. Training is decoupled: the detector is trained first, its detections are cached, and the re-scorer is trained on the cached detections, which keeps the ablation clean.

![AADMN pipeline](aadmn-graph-rescoring/architecture.png)

![Accuracy ablation](aadmn-graph-rescoring/ablation.png)

## The lesson

Benchmark the simple baseline properly before paying for attention, and let held-out results — not fashion — choose the architecture.

## Project material

The [`aadmn-graph-rescoring/`](aadmn-graph-rescoring/) folder contains the full project documentation from the AADMN (Adaptive Attention-based Dynamic Mesh Networks) work this talk is based on:

- [`methodology.md`](aadmn-graph-rescoring/methodology.md) — detector, caching, graph construction, re-scorer, training
- [`architecture.md`](aadmn-graph-rescoring/architecture.md) — stage-by-stage architecture and model specs
- [`results.md`](aadmn-graph-rescoring/results.md) — full results, ablation arc, and negative-result analysis
- [`code-availability.md`](aadmn-graph-rescoring/code-availability.md) — code release plan (withheld pending publication)
- Figures: architecture, scene graph, ablation, efficiency, and attention weights

Original repository: https://github.com/Shafiya0101/aadmn-graph-rescoring

## Status

Pre-publication — a manuscript based on this work is in preparation, and the source code is withheld pending publication (see [`code-availability.md`](aadmn-graph-rescoring/code-availability.md)). **Confirmed speaker presentation:** Voxel51 AI, ML and Computer Vision Meetup, online (Zoom), 22 April 2027, 18:00–20:00 Paris time. This work has also been submitted as a talk proposal to other 2027 AI, Python, and computer-vision conferences and is awaiting decisions there.

## Collaborators

- **Shafiya Kausar** — author of the AADMN project documentation in [`aadmn-graph-rescoring/`](aadmn-graph-rescoring/) (see its `LICENSE` and `CITATION.cff`)
- **Muhammad Ahsan Tariq** — collaborator on the project; Paris-based MBA student at IPLME with a BSc in Computer Science, moving from Unity game development into data engineering and AI/ML
  - GitHub: https://github.com/ahsan-rana007
  - Portfolio: https://ahsan-rana007.github.io/Portfolio/
