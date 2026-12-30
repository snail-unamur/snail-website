---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Machine Learning for Test Prioritization and Selection in Odoo, an Open-Source ERP System"
summary: ""
authors: 
 - youssef-fiher
tags: 
  - Msc Thesis
  - Finished
  - Software Testing
  - Machine Learning
  - Artificial Intelligence
  - University Industry Collaboration
categories: []
date: 2025-09-15T12:08:19+02:00

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: "Average Feature Importance According to the XGBoost Ranker"
  focal_point: ""
  preview_only: false

links:
  - type: pdf
    url: "https://researchportal.unamur.be/en/studentTheses/priorisation-et-s%C3%A9lection-par-apprentissage-automatique-des-tests/"
  - type: dataset
    url: "https://github.com/snail-unamur/odoo-test-priorisation"
---

This thesis addresses the problem of test case prioritization in the context of Odoo 19.0, a large-scale open source Enterprise Resource Planning (ERP) system. In a continuous integration environment where a large standard test suite is executed after each commit regardless of the scope of the changes, the time required to detect potential regressions becomes a significant bottleneck. This work proposes a hybrid approach that ranks tests by their relevance to the modifications introduced by a given commit, in order to surface critical failures earlier in the testing process.

The proposed method combines the Sentence-BERT (SBERT) language model to compute semantic similarity between commit diffs and test names, with learning-to-rank models : XGBoost Ranker, LightGBM Ranker, and RankNet. These models leverage this similarity alongside structural features, including module membership, inter-module dependencies, shared keywords, and historical relevance. The dataset is built from 30 fix commits spanning 12 modules, using a soft labeling scheme that assigns each test a continuous relevance score.

Validation through Leave-One-Commit-Out Cross-Validation (LOO-CV) and mutation-based testing shows that the hybrid approach outperforms the considered baselines, namely random ordering, the module-based baseline, and the SBERT-only baseline. The evaluation relies on two ranking metrics: Average Percentage of Faults Detected (APFD) and Normalized Discounted Cumulative Gain at 20 positions (NDCG@20). The results show that critical tests are ranked in the top positions, suggesting that combining semantic embeddings, structural features, and learning-to-rank models provides a viable strategy for reducing regression detection time in large-scale modular ERP systems.
