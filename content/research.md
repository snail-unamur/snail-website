---
title: 'Research'
date: 2024-05-19
type: landing

# Page sections
sections:
    - block: portfolio
      id: projects
      content:
        title: Research projects
        subtitle: Here are the current and past research projects of the team.
        count: 0
        page_type: projects
        filters:
            folders:
                - research-projects
        buttons:
          - name: Ongoing
            tag: Ongoing
          - name: Finished
            tag: Finished
        default_button_index: 0
        archive:
          enable: true
          text: View All Projects
      design:
        columns: 3
        fallback_icon: academic-cap
    - block: collection
      id: publications
      content:
        title: Latest publications
        text: 
        count: 9
        page_type: publications
        sort_by: Date
        sort_ascending: false
        filters:
          folders:
            - publications
        archive:
          enable: true
          text: All publications
          link: /publications/
      design:
        view: article-grid
        columns: 3
        fill_image: false
---
