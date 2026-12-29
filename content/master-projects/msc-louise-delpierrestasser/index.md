---
# Documentation: https://wowchemy.com/docs/managing-content/

title: "Optimizing Human–AI Collaboration in Software Development"
summary: ""
authors: 
 - louise-delpierrestasser
tags: 
  - Msc Thesis
  - Finished
  - Artificial Intelligence
  - Large Language Model
  - Onboarding
categories: []
date: 2025-09-15T12:08:19+02:00

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: "Meet Camille"
  focal_point: ""
  preview_only: false



links:
  - type: code
    url: "https://github.com/snail-unamur/Camille"
  - type: pdf
    url: "https://researchportal.unamur.be/en/studentTheses/genai-support-to-write-onboarding-documents-for-open-source-proje/"

---

A successful onboarding is important for an open-source project. However, good onboarding is a challenge for newcomers to the project: indeed, onboarding is done through the
documentation available in the files. Documentation is one of the barriers identified by Steinmacher et al. It is not always complete, of lower quality, and sometimes non-existent. Open-source projects’ documentation have a README file that provides an overall description of the project and a CONTRIBUTING file that provides the steps to contribute and more technical information about the project. They usually serve as the entry points for newcomers into the open-source project. In this thesis, we designed Camille, a tool that helps contributors in the writing of README and CONTRIBUTING files using a LLM model to detect which information is present or missing in both files. Camille also makes recommendations to guide the contributors on how to improve the documentation.

To realise this idea, we developed a website that uses the llama-3.3-70b-versatile model from Groq. The user provides the file they want to analyse, and the LLM behind Camille sends a message indicating the information that is present or missing according to the criteria. We conducted a questionnaire and an empirical analysis to evaluate Camille. The questionnaire collects user feedback on Camille’s usefulness and usability. An empirical analysis allows us to assess the accuracy of the LLM’s responses. The results we received are positive regarding the usefulness and usability of Camille, as well as the accuracy of the LLM’s responses. More than 60% of the participants found that the recommendations we were made interesting and relevant.

The internship was done with Prof. [Carolin Brandt](https://carolin-brandt.de/) at the [SERG Group](https://se.ewi.tudelft.nl/), TU Delft.
