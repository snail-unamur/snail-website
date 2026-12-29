---
# Leave the homepage title empty to use the site title
title: 'Home'
date: 2022-10-24
type: landing
sections:
  - block: hero
    id: intro
    content:
      title: "Welcome to the SNAIL Team website"
      text: | 
            *Producing good software is hard!*<br/>
            The Software Normalization Assessment and Improvement Lab aims to study how to make software development easier for students, practitioners and researchers all over the globe and from all walks of life."
      primary_action:
        url: '/about'
        text: About our Lab
        icon: 'light-bulb-solid'
      secondary_action:
        text: Meet the team
        url: '/about/#team'
        icon: 'user-group-solid'
    design:
      spacing:
        padding: ['0', '0', '0', '0']
        margin: [0, 0, 0, 0]
      background:
        image:
          # Add your image background to `assets/media/`.
          filename: logo-snail.png
          filters:
            brightness: 1.0
          size: 256px
          position: top center
          parallax: false
  - block: collection
    id: featuredposts
    content:
      title: Featured posts
      count: 3
      filters:
        folders:
          - posts
        featured_only: true
    design:
      view: article-grid
      columns: 3
  - block: collection
    id: news
    content:
      title: More posts
      text: 'Recent news from the team (depending on the time available to write posts 😅).'
      # Page type to display. E.g. post, talk, publication...
      page_type: posts
      # Choose how many pages you would like to display (0 = all pages)
      count: 6
      # Page order: descending (desc) or ascending (asc) date.
      order: desc
    design:
      # Choose a layout view
      view: article-grid
      columns: 3
      # Reduce spacing
      spacing:
        padding: [0, 0, 0, 0]
  - block: collection
    content:
      title: Latest publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
---
