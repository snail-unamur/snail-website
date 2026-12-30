---
title: "Le laboratoire SNAIL à la conférence internationale ASE 2026"
date: 2026-10-16
# If provided, this date will be used for sorting on the website
# lastmod: 2027-01-15

# Authors (reference data/authors/*.yaml)
authors:
  - xavier-devroey

# See https://snail.info.unamur.be/tags/ for the list of available tags or add new ones
tags:
  - Academic Life
  - Software Testing
  - Software Engineering
  - Energy Consumption

categories: []

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: Smart
  preview_only: false

# Summary
# summary:

reading_time: true
featured: false
draft: false
---

Du 12 au 16 octobre 2026, je suis parti avec l'équipe SNAIL à la 41e édition de la conférence internationale IEEE/ACM sur l'ingénierie logicielle automatisée (ASE 2026), qui s'est tenue à Munich, en Allemagne. Référence majeure du domaine, cette conférence rassemble chaque année les chercheurs et praticiens travaillant sur l'automatisation de l'analyse, de la conception, du développement, des tests et de la maintenance des logiciels. Ce fut l'occasion pour le laboratoire d'y présenter deux contributions issues de nos travaux de recherche.

## UltraInstinctVR : tester automatiquement les applications de réalité virtuelle

Gerry Longfils a présenté **UltraInstinctVR**, un outil qui automatise la génération et l'exécution de tests système pour les applications de réalité virtuelle développées avec Unity. Alors que la VR s'impose dans des domaines exigeants comme la formation chirurgicale ou le marketing industriel, l'adoption durable de ces applications reste freinée par l'absence d'approches de test systématiques et reproductibles adaptées à ces applications.

Le développement d'UltraInstinctVR a débuté lors du stage de master de Gerry dans l'équipe d'Arnaud Blouin à l'Université de Rennes. L'outil constitue aujourd'hui le point de départ de sa thèse au sein du laboratoire SNAIL : il servira notamment à étudier comment les développeurs VR écrivent leurs tests, quels types de défauts peuvent être détectés, et comment définir et traiter le problème de l'oracle en test logiciel pour des interactions multimodales.

Évalué sur dix applications VR open source, où il a surpassé les approches existantes en termes de détection de défaillances uniques, l'outil a fait l'objet d'une extension présentée à ASE : une étude empirique menée auprès de dix développeurs VR, mettant en évidence sa fiabilité et son efficacité.

L'article, intitulé « UltraInstinctVR: A Model-Based Tool for Automated System Testing of VR Applications », est disponible sur le [site du laboratoire](https://snail.info.unamur.be/publication/longfils-2026/).

## EnergyTrackr : traquer les régressions de consommation énergétique du logiciel

Quelques jours plus tard, c'était au tour de Jérôme Maquoi de monter sur scène pour présenter **EnergyTrackr**, un outil open source capable de détecter, classer et visualiser automatiquement les régressions de consommation d'énergie (c'est-à-dire les augmentations involontaires de consommation) tout au long de l'historique des commits d'un projet Git. L'efficacité énergétique étant désormais reconnue comme une dimension à part entière de la qualité logicielle, EnergyTrackr parcourt les commits, reconstruit chaque révision et mesure la consommation au niveau applicatif en exécutant la suite de tests via l'utilitaire Linux `perf` basé sur RAPL, en appliquant les bonnes pratiques de mesure (warm-up, randomisation, répétition, contrôle thermique). Les résultats sont analysés au moyen d'un pipeline statistique qui filtre les valeurs aberrantes, classe les changements selon plusieurs critères, puis les présente sous forme de rapports interactifs.

EnergyTrackr a été initialement développé par François Bechet dans le cadre de son stage de master à la Delft University of Technology, sous la supervision de Luís Cruz. Notre équipe a ensuite repris l'outil pour l'utiliser dans le cours de Test et Qualité du master en software engineering de la Faculté d'informatique, où des étudiants ont pu l'expérimenter. Jérôme Maquoi poursuit aujourd'hui son développement pour explorer comment l'historique des modifications du code peut contribuer à améliorer la prévention des régressions énergétiques.

L'article, intitulé « EnergyTrackr: A Modular Energy Regressions Detection Tool » et signé François Bechet, Jérôme Maquoi, Benoît Vanderose et moi-même, est disponible sur le [site du laboratoire](https://snail.info.unamur.be/publication/bechet-2026/).

## Une conférence riche en échanges

Au-delà de nos deux présentations, cette édition était particulièrement marquée par l'omniprésence de l'intelligence artificielle et des grands modèles de langage dans le développement logiciel : agents logiciels autonomes, génération de code, réparation automatique de programmes, vérification des systèmes basés sur l'IA, et les questions de confiance et de validation qui accompagnent ces approches.
