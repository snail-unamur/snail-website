---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "A Study of the Relationship Between Sentiment and Software Quality in Pull Requests"
summary: ""
authors: 
 - noe-remy
tags: 
  - Msc Thesis
  - Finished
  - DevEx
  - Code Review
  - Software Quality
categories: []
date: 2025-09-15T12:08:19+02:00

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: "Proportion of merged (PR state = 1) and rejected (PR state = -1) PRs per bin of mean discussion polarity (bin width 0.1)."
  focal_point: ""
  preview_only: false

links:
  - type: pdf
    url: "https://researchportal.unamur.be/en/studentTheses/sentidex/"
  - type: dataset
    url: https://doi.org/10.5281/zenodo.20430567

---

Developer Experience (DevEx) refers to the range of experiences developers may encounter in their work. A negative DevEx has detrimental effects on
productivity and the quality of the work produced. However, social aspects are often overlooked in software quality assessment processes. These processes
rely on quality models that use quantitative metrics, whereas DevEx is more often measured qualitatively. This thesis therefore examines the link between software quality and sentiment analysis of Pull Request (PR) discussions. Submitting and reviewing PRs is a common experience for developers.

To this end, a script for automatically extracting code metrics from the CK tool and using GitHub API was implemented. A dataset listing the quality metrics of 429 PRs, spread across 10 Java projects, was compiled and analyzed. The results show no correlation between the quality of the code delivered in PRs and the sentiment of the discussion threads. It was observed that PRs leaning toward positive or negative sentiment are generally rejected. No correlation could also be demonstrated between the sentiment of the discussions and the impact that a project’s contributors have on it.
