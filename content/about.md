---
title: About
type: landing
sections:
  - block: markdown
    content:
      title: About SNAIL
      text: >
        We are the Software Normalization Assessment and Improvement Lab, a team of researchers from the [Computer Science Faculty of the University of Namur](https://www.unamur.be/info) and the [PReCISE research group of the Namur Digital Institute](https://nadi.unamur.be/research-centers/precise) of the University of Namur.  
          
        We work on a problem that practitioners live with daily but that the literature still handles piecemeal: it is hard to produce good software, and just as hard to tell whether software is good. Our research therefore treats quality assessment and testing as something that cannot be separated from the people who do it (the practices, the teams, the tools and the incentives around them) and aims to turn quality from an intuitive judgement into something that can be measured, discussed and improved.  
          
        We are researchers, but we are not interested in research that stops at the lab door. Software engineering is a field in which the practitioners are ahead of the papers as often as the other way round, so we work with industry and with public organisations: to start from problems that actually occur, and to hand back tools, methods and evidence that are usable outside a paper.  
          
        Check out our [research](/research) and [MSc thesis](/mscthesis) to get an idea of what we do.  
          
        ![Logos of the PRECISE-NADI research center and the Computer Science Faculty](logos.png)
  
  - block: research-areas
    content:
      title: Our topics of interest include 
      subtitle: (but are far from limited to)
      text: >
        Generative AI is changing how software is developed. From the perspectives below, we study how practices are evolving across the software development lifecycle and design new approaches that support responsible development and help teams build reliable software:
      items:
        - name: Software Quality Improvement 
          description: "Making quality something teams can act on rather than guess at: measuring it, understanding how code, process and people shape it, and giving developers and organisations the means to improve it in practice."
          url: '/tags/software-quality/'
          topics: 
            - Code Review
            - Green Coding
          icon: arrow-path
        - name: Software Testing
          description: "Establishing, with justified confidence, that a program behaves as intended - and of the techniques that make this affordable at scale: generating, selecting, prioritizing and evolving test cases, deciding when the evidence is sufficient, and, increasingly, keeping an eye on what executing those tests costs."
          url: '/tags/software-testing/'
          topics: 
            - Test Generation and Augmentation
            - Model-based Testing
          icon: bug-ant-solid
        - name: AI for Software Engineering 
          description: "Enabling how learning-based techniques — from repository mining to Generative AI — to take over parts of software quality assurance that resist classical automation, while keeping the developer in control: knowing to what extent a model can help and where it only produces plausible-looking noise."
          url: '/tags/artificial-intelligence/'
          topics: 
            - AI-Assisted Conformity Assessment
            - Code Comprehension
            - Vibe/Agent-based Coding Practices
          icon: wrench-screwdriver-solid
        - name: Developer Experience
          description: "Focusing on developer as the other half of the software process: how the tools, environments and practices around them shape their cognitive load, their collaboration and their sense of what is worth doing, and how to design those things so that people can work sustainably rather than merely work around them."
          url: '/tags/devex/'
          topics: 
            - Creative Coding
            - Cognitive Biases
            - Impact of GenAI on DevEx
          icon: computer-desktop-solid
        - name: Socio-Technical Aspects
          description: "Reframing software development as a joint property of the technology and the organisation: how code quality, technical debt, documentation and processes interact with communication, team structure, personality, practices and power relations — and how that interaction explains outcomes that neither a purely technical nor a purely human reading can account for."
          url: '/tags/socio-technical-factors/'
          topics: 
            - Onboarding Developers
            - Socio-Technical Debt
          icon: chat-bubble-left-right-solid
        - name: Agile Methods
          description: "Investigating what happens in practice when a team adopts an agile mindset, values, principles, and practices: how well this way of working suits different individuals, how personality, team composition, and context shape the outcomes, and whether agility can be measured rather than merely claimed."
          url: '/tags/agile/'
          topics: 
              - Team Management
          icon: user-group-solid
    design:
      # See Page Builder docs for all section customization options.
      # Choose how many columns the section has. Valid values: '1' or '2'.
      layout: cards
  - block: contact-info
    content:
      title: Contact us
      subtitle: 
      visit_title: Visit our lab
      connect_title: Connect with us
      email: snail.info@unamur.be
      social:
        - icon: brands/linkedin
          url: https://www.linkedin.com/showcase/snail-team/
        - icon: brands/github
          url: http://github.com/snail-unamur
  - block: team-showcase
    id: team
    content:
      title: Meet the team
      subtitle:
      text: Here is the list of current and past SNAILees.
      user_groups:
        - Faculty
        - Postdocs
        - PhD Students
        - MSc Students
        - Visitors
        - name: Alumni
          sort_by: graduation_year
          sort_ascending: false
      sort_by: name_family
      sort_ascending: true
    design:
      show_role: true
      show_organizations: true
      show_interests: true
      max_interests: 3
      show_social: true
      align: center
      max_columns: 4
      show_empty_groups: false
---