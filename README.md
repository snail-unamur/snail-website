# SNAIL website

[![Netlify Status](https://api.netlify.com/api/v1/badges/f3d3682d-9ae5-4efa-85d7-2c9943bca46f/deploy-status)](https://app.netlify.com/sites/snail-unamur/deploys)

{{</* toc */>}}

## Adding elements to the SNAIL Website

### Team members

Team members are listed in [data/authors/](data/authors/). Each team member has its own subdirectory, corresponding to their **firstname-lastname** (a.k.a., *slug*). *Please use this slug identifier (i.e., firstname-lastname) instead of their full name when encoding authors for publications, projects, and news to ensure proper linking on the website.*

Each user must be part of one of the following user groups (`user_groups:`):

- Faculty
- Postdocs
- PhD Students
- MSc Students
- Visitors
- Alumni (must also have a `graduation_year:` value defined)

Here is a template to add in [data/authors/](data/authors/)`firstname-lastname.yaml` (pictures should be add in [assets/media/authors](assets/media/authors)/`firstname-lastname.jpeg`):

```yml
# Schema: hugoblox/author/v1
---
schema: hugoblox/author/v1
slug: firstname-lastname
is_owner: false
name:
  display: Firstname Lastname
  given: Firstname
  family: Lastname
  # pronouns: she/her
  # pronouns: he/him
  # pronouns: they/them
# status:
#   icon: '🥳'
# Specify the role within the team (Alumni members have the last role they add when leaving the team).
# role: Faculty
# role: Postdoc
# role: PhD Student
role: Msc Student
# role: Visitor
# bio: 
affiliations:
  - name: University of Namur
    url: https://unamur.be
# links:
#   - icon: hero/globe-alt
#     url: https://researchportal.unamur.be/fr/persons/eid/
#     label: Website
#   - icon: at-symbol
#     url: mailto:firstname.lastname@unamur.be
#     label: E-mail
#   - icon: brands/linkedin
#     url: https://www.linkedin.com/in/handle/
#     label: LinkedIn
#   - icon: brands/github
#     url: https://github.com/handle
#     label: GitHub
  # - icon: academicons/google-scholar
  #   url: https://scholar.google.com/citations?user=ref
  #   label: Google Scholar
  # - icon: academicons/orcid
  #   url: https://orcid.org/0000-0002-0000-0000
  #   label: ORCID
# See https://snail.info.unamur.be/tags/ for the list of interests
interests:
  - Software Development
user_groups:
  # - Faculty
  # - Postdocs
  # - PhD Students
  - MSc Students
  # - Visitors
  # - Alumni
```

### Research Projects

Research projects are listed in [content/research-projects/](content/research-projects/). Each project has its own subdirectory with a file (`index.md`) describing the project. Here is a template:

```md
---
title: 'ACCRONYM'
summary: ""
authors:
  - firstname-lastname
# See https://snail.info.unamur.be/tags/ for the list of available tags or add new ones
tags:
  - Funded
  - Ongoing
#  - Finished
categories: []
# Starting date
date: 2027-01-01
# links:
#   - type: site
#     url: https://
# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: false

---

<!--- Add more information here -->

<!--- Funding information -->
The XYZ project (No. 123456789), funded by the Public Service of Wallonia (SPW Recherche).

<!-- Logo of the funding agency (see assets/media for available logos or add a new one there using filename logo-agency.png)
<center>
  {{< figure src="logo-spw.png">}}
</center>
-->

```

### Master thesis

Research projects are listed in [content/master-projects/](content/master-projects/). Each project has its own subdirectory named after the master students `msc-firstname-lastname` with a file (`index.md`) describing the project. Here is a template:

```md
---
title: "The title of the project, then master thesis once defended"
summary: ""
# Master students must be added as team members
authors: 
 - firstname-lastname 
 # See https://snail.info.unamur.be/tags/ for the list of available tags or add new ones
tags: 
  - Msc Thesis
  - Ongoing
#  - Finished
categories: []
# Starting date
date: 2027-09-15
# Featured image can be extracted from the manuscript
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
# image:
#   caption: ""
#   focal_point: ""
#   preview_only: false
# To be updated once the thesis has been uploaded to the research database (pure)
# links:
#  - type: pdf
#    url: "https://researchportal.unamur.be/en/studentTheses/XYZ"
---

<!-- More information about the project. To be replaced by the abstract once the thesis has been defended -->

```

### Publications

Publications are available in [content/publications/](content/publications/). Each publication has its own subdirectory, corresponding to the key `first author's last name-year`, followed by a letter if multiple publications have been accepted on the same year. Each folder should contain:

- `index.md` contains the information about the publication (see the template hereafter).
- `cite.bib` contains the reference to the publication in Bibtex format.
- `featured.(png|jpg)` is a figure used as a preview of the paper, displayed before the abstract.

```md
---
title: "Title of the publication"

# Publication date
date: 2027-01-01
# PublishDate
# Schedule page publish date (NOT publication's date).
publishDate: 2027-03-05

authors: 
    - firstname-lastname
    - External Author

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
publication_types: ['paper-conference']
# publication_types: ['article-journal']
# publication_types: ['book']
# publication_types: ['report']
# publication_types: ['chapter']

# Publication metadata — structured fields used by citation styles and BibTeX export.
publication:
  name: ""*2026 IEEE/ACM International Conference on Software Engineering*""
  short_name: "ICSE"

hugoblox:
  ids:
    doi: "10.1145/3744916.3773124"

abstract: "Here comes the abstract"

featured: false

# See https://snail.info.unamur.be/tags/ for the list of available tags or add new ones
tags:
    - Software Development

# Add links to external resources like implementation or replication package (dataset).
# links:
#   - type: code
#     url: 
#   - type: dataset
#     url: 
#   - type: slides
#     url: 
#   - type: source
#     url: 
#   - type: video
#     url: 

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: ""
  focal_point: Smart
  preview_only: false

# Associated Projects from [content/research-projects](content/research-projects) or [content/master-projects](content/master-projects)
projects: 
    - cyberexcellence

---

<!-- Add more information about the paper here -->

```

### Posts

Posts are available in [content/post/](content/post/). Each news has its own subdirectory respecting the format `year-month-day-id` with an `index.md` file and an illustration `featured.(jpg|png)`. Here is a template for a new post ([HugoBlox's Markdown Cheat Sheet](https://hugoblox.com/docs/guide/writing)):

```md
---
title: "Title of the post"
date: 2027-01-01
# If provided, this date will be used for sorting on the website
# lastmod: 2027-01-15

# Authors (reference data/authors/*.yaml)
authors:
  - fist-last

# See https://snail.info.unamur.be/tags/ for the list of available tags or add new ones
tags:
  - Academic Life
  - Education
  - Software Development

categories: []

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: Smart
  preview_only: false

# Summary
summary: "Brief summary"

reading_time: true
featured: false
draft: false
---

Your blog post content in Markdown.
```

## Building and deploying locally

To build the website locally, you need to have [goHugo](https://gohugo.io/) installed on your machine (see the [installation documentation](https://gohugo.io/installation/)).

To build and start the website locally, use the command:

```bash
hugo server
```

For more advanced usages, see the [HugoBlox CLI documentation](https://hugoblox.com/docs/start/cli).

### Checklist before commit

Please check before committing your changes **via a pull request** that:

- authors of the SNAIL team  have been added using their identifier, corresponding to the name of the folder [data/authors/](data/authors/) (for example, `xavier-devroey` or `benoit-vanderose`), to ensure proper referencing on the website;
```
authors:
  - john-doe
  - jane-doe
  - Another Author
```

- the tags you used make sense and are consistent with the existing tags. Have a look at the list available on the [SNAIL website](https://snail.info.unamur.be/tags/) or add you own tags for new research topics;
```
tags:
  - Topic1
  - Topic2
```

- the projects linked to the publication or post have been properly referenced. For instance, if the publication is part of a master or phd thesis, add the reference to the list of projects.
```
projects:
  - msc-john-doe
```

## Pointers

- [Docs](https://hugoblox.com/docs/)
- [Academic CV base template](https://github.com/HugoBlox/hugo-theme-academic-cv/) (contains various examples)
- [HugoBlox](https://github.com/HugoBlox/kit) — help others find it
