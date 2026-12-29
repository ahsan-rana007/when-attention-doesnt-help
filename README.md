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

## The lesson

Benchmark the simple baseline properly before paying for attention, and let held-out results — not fashion — choose the architecture.

## Status

This work has been submitted as a talk proposal to 2027 AI, Python, and computer-vision conferences and is awaiting decisions. Code and experiment details will be added here as they are cleaned up for release.

## Author

Muhammad Ahsan Tariq — Paris-based MBA student at IPLME with a BSc in Computer Science, moving from Unity game development into data engineering and AI/ML.

- GitHub: https://github.com/ahsan-rana007
- Portfolio: https://ahsan-rana007.github.io/Portfolio/
