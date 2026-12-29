---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Design of an Ergonomic Mobile Code Review Environment"
summary: ""
authors: 
 - arturo-mozzon
 - pawel-jalbrzykowski
tags: 
  - Msc Thesis
  - Finished
  - DevEx
  - Code Review
categories: []
date: 2025-09-29T12:08:19+02:00

# Optional external URL for project (replaces project detail page).
external_link: ""

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: "List of pull requests to review: each card displays the size of the change and static analysis counts, and PRs with critical findings are explicitly flagged."
  focal_point: ""
  preview_only: false



links:
  - type: pdf
    url: "https://researchportal.unamur.be/en/studentTheses/blade-runner/"

---

Code review is a key practice in modern software development, yet it remains largely confined to desktop workstations. This thesis focuses on designing a code review environment suited to mobile devices (smartphones and tablets) where reading and navigating source code is particularly challenging. We first survey the state of the art in static code analysis tools (SonarQube, CodeScene), software visualization techniques (CodeCity, Sankey diagrams, dependency graphs), and mobile ergonomics. Based on these findings, we propose several code visualization methods tailored for small screens and implement them in a mobile application prototype called Blade Runner, which interfaces with the GitHub API. The proposed methods are evaluated with users to assess their relevance for mobile code review.

{{< linkedinupdate "urn:li:activity:7499008454414651392" >}}
