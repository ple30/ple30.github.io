---
title: "Self-Consistency in LLM-generated Explanations"
excerpt: "Enhanced self-consistency checks in **LLM** Explanations by developing a perturbation strength measure<br/><img src='/images/self-consistency-thumbnail.jpg' width='280' style='max-width:100%;height:auto;' alt='Self-consistency project thumbnail'>"
collection: portfolio
date: 2026-11-09
---
- Conducted large-scale experiments on HPC infrastructure comparing the behaviour of 4 LLMs under input vs. Chain-of-Thought perturbations across 4 multi-hop QA datasets
- Proposed a perturbation strength measure using an LLM-as-judge approach, achieving strong correlations (>0.86) with human-annotated strengths
- Identified more than 50% of perturbations in existing datasets exhibiting low perturbation strength, revealing limitations in current perturbation-based assessment of self-consistency

- [**Code**](https://github.com/ple30/enhance-self-consistency-check.git)
- [**Paper**](https://doi.org/10.48550/arXiv.2609.30849)
