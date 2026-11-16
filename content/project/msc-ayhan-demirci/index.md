---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Robustness of Federated Learning AgainstPoisoning Attacks: Replication and Critical Evaluation of theFedDMC Algorithm"
summary: ""
authors: 
 - ayhan-demirci
tags: 
  - Msc Thesis
  - Finished
  - Machine Learning
  - Replication Study
categories: []
date: 2025-09-15T12:08:19+02:00

# Optional external URL for project (replaces project detail page).
external_link: ""

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: "Overview of FedDMC. The server collects every client’s model update and runs three modules in turn: dimensionality reduction with PCA, binary tree-based clustering with noise (BTBCN), and the self-ensemble correction (SEDC, labelled SEIC in the original figure). It then drops the updates flagged as malicious and averages the rest. Reproduced from [Mu et al., 2024, Fig. 1]."
  focal_point: ""
  preview_only: false

# Custom links (optional).
#   Uncomment and edit lines below to show custom links.
# links:
# - name: Follow
#   url: https://twitter.com
#   icon_pack: fab
#   icon: twitter

url_code: ""
url_pdf: "https://researchportal.unamur.be/en/studentTheses/robustness-of-federated-learning-againstpoisoning-attacks/"
url_slides: ""
url_video: ""

# Slides (optional).
#   Associate this project with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides = "example-slides"` references `content/slides/example-slides.md`.
#   Otherwise, set `slides = ""`.
slides: ""
---

Federated learning trains a shared model without collecting the data, which also exposes it to poisoning: a malicious client can corrupt the global model through the updates it sends. This thesis replicates FedDMC (IEEE TDSC 2024), a detection defense, from the code its paper designates, on MNIST, against four poisoning attacks and three baseline defenses. The published detection can be reproduced, but only after a correction the paper never mentions: the released code trains with the Adam optimizer, and that undocumented default silently breaks detection for two of the four attacks. However, with the SGD optimizer described in the paper, detection is perfect on all four attacks. The replication also documents further gaps between paper and code (a broken data-split flag, swapped metric labels, a different default clustering method), and shows the released baselines are simplified versions of the published methods, so the paper’s comparison cannot be checked from its own artifact. The logs from all 82 complete runs are public in a replication package. The general lesson is that a published defense result needs to be verified by an independent replication before it can be trusted.
