---
title: "How developers experience debugging unfamiliar codebases with code tours generated and evaluated by local LLMS"

# Publication date
date: 2027-03-01
# PublishDate
# Schedule page publish date (NOT publication's date).
publishDate: 2026-12-29

authors: 
    - martin-balfroid
    - Julien Albert
    - dzenetan-aliti
    - xavier-devroey
    - benoit-vanderose

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# publication_types: ['paper-conference']
publication_types: ['article-journal']
# publication_types: ['book']
# publication_types: ['report']
# publication_types: ['chapter']

# Publication metadata — structured fields used by citation styles and BibTeX export.
publication: "*Information and Software Technology*"

hugoblox:
  ids:
    doi: "10.1016/j.infsof.2026.108408"

abstract: "Code tours are interactive onboarding documentation that guides developers through a codebase, and large language models (LLMs) can synthesize them automatically. This study examines how developers' trust in, and experience with, code tours is shaped by component properties such as description detail and tour length. To our knowledge, it is the first to jointly evaluate, in a user study, open-weight LLMs for generating and evaluating debugging-focused code tours. We built a pipeline that generated code tours from Java bugs mined from 2025 GitHub commits, with each tour independently judged by two LLMs; 26 developers with varying backgrounds then explored the tours in a think-aloud study, and three authors qualitatively coded the interviews. Developers preferred tours that scaled detail with code length, avoided restating what the code made clear, were easily scannable, and adopted a guiding tone — though some preferences were mutually exclusive, such as the use of imperative mood. Stack traces were often insufficient to identify relevant steps, developers trusted descriptions they perceived as human-written more than AI-generated ones, and LLM-as-judge proved unreliable, exhibiting confabulation, sycophancy, and incoherence. Code tours should highlight elements, balance detail, and disclose AI authorship to support trust calibration."

featured: false

# See https://snail.info.unamur.be/tags/ for the list of available tags or add new ones
tags:
    - Onboarding
    - Large Language Model
    - Artificial Intelligence
    - DevEx
    - 

# Add links to external resources like implementation or replication package (dataset).
links:
  - type: code
    url: 'https://github.com/balfroim/HumanFactorsCodeTour'
  - type: dataset
    url: 'https://doi.org/10.5281/zenodo.21628482'
#   - type: slides
#     url: 
#   - type: source
#     url: 
#   - type: video
#     url: 

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: "Graphical abstract"
  focal_point: Smart
  preview_only: false

# Associated Projects from [content/research-projects](content/research-projects) or [content/master-projects](content/master-projects)
projects: 
    - cyberexcellence

---

**Context:** Code tours are interactive, onboarding documentation that guides developers through a codebase. Large Language Models (LLMs) can automatically synthesize code tours.

**Objectives:** This study assesses how developers’ trust and experience with code tours are influenced by component properties, such as description detail or tour length. To our knowledge, it is also the first to jointly evaluate, in a user study, open-weight LLMs for generating and evaluating debugging-focused code tours.

**Method:** We built a pipeline that generated and evaluated code tours from real reproducible bugs. Twenty-six developers with varying backgrounds participated in a user study. In total, 26 code tours were authored from real Java bugs mined from 2025 GitHub commits, with each tour independently judged by two different LLMs, resulting in 52 evaluated configurations. Participants thought aloud as they explored each tour. Three authors qualitatively coded the interviews to identify recurring themes.

**Results:** Developers generally preferred tours that scaled detail with the code length, avoided merely restating code, were easily scannable, and adopted a guiding tone. However, some preferences were mutually exclusive, such as the use of imperative mood. Stack traces were often insufficient to identify all steps developers found relevant. Developers also trusted descriptions they perceived as human-written more than those they believed were AI-generated. Finally, LLM-as-judge is unreliable for code tour evaluation, as participants reported confabulations, sycophancy, and incoherence.

**Conclusion:** Code tours should avoid restating what the code makes clear, highlight elements (e.g., lines), and balance details; detail may need to scale with segment length, and a guiding tone and scannable structure; and disclosure of AI authorship could further support trust calibration.
