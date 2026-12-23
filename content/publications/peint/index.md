---
title: 'A general framework for modelling realistic protein evolution in time'

# Authors
authors:
  - Antoine Koehl*
  - Sebastian Prillo*
  - Yufan Cao
  - Matthew Liu
  - Junhao Xiong
  - Lillian Weng
  - David F. Savage
  - Yun S. Song
# Shown under the author list in the publications list.
author_footnote: '* Equal contribution'

date: '2026-12-02T00:00:00Z'

# Schedule page publish date (NOT publication's date).
publishDate: '2026-02-20T00:00:00Z'

# Publication type.
publication_types: ['article']

# Publication name and optional abbreviated publication name.
publication: '*Nature*'
publication_short: '*Nature*'

abstract: |
  Models of protein evolution are foundational to biology, underpinning essential techniques such as phylogenetic tree inference, ancestral sequence reconstruction, multiple sequence alignment, variant effect prediction, and protein design. Historically, for computational tractability, these models have relied on the simplifying - but biologically unrealistic - assumption that sites in a given protein evolve independently of each other. A crucial test of any evolutionary model is its ability to simulate realistic evolutionary trajectories, but the independent-sites assumption leads to simulations that poorly reflect the complexity of natural protein evolution. Here we introduce PEINT (Protein Evolution IN Time), a flexible and generalizable deep learning framework for modeling how the entire protein sequence evolves over time while incorporating complex interactions between sites. This framework enables learning realistic patterns of constrained evolutionary transitions directly from millions of protein sequences spanning diverse fold families. Furthermore, unlike classical models that require pre-aligned sequences, PEINT learns indel dynamics directly from raw, unaligned sequences, thereby eliminating potential biases from alignment errors that can lead to incorrect inference of evolutionary patterns. By capturing higher-order epistatic interactions and modeling insertion-deletion processes that classical models typically ignore, PEINT accurately reproduces key signatures of natural evolution, including conservation patterns and family-specific dynamics. When simulating evolution along phylogenetic trees, PEINT generates highly novel sequences that preserve protein function, which we validate through experimental characterization of simulated carbonic anhydrase variants that retain enzymatic activity. PEINT thus enables realistic simulation of protein evolution that explores new sequence space while respecting structural and functional constraints. This evolution-informed generative modeling framework offers a powerful new tool for advancing both phylogenetic inference and protein engineering.

# Summary. An optional shortened abstract.
summary: PEINT, a deep model of whole-sequence protein evolution over time that captures epistasis and indels, generates realistic trajectories and functional proteins.

tags:
  - Protein Evolution
  - Generative Models
  - Phylogenetics
  - Protein Language Models
  - Evolution & Sequence Modeling

featured: true
layout: redirect
redirect_url: "https://www.nature.com/articles/s41586-026-11370-1"

hugoblox:
  ids:
    doi: 10.1038/s41586-026-11370-1

links:
  - type: custom
    label: Paper
    icon: hero/document-text
    url: "https://www.nature.com/articles/s41586-026-11370-1"
  - type: code
    url: "https://github.com/songlab-cal/peint"
  - type: custom
    label: Reproducibility Code
    icon: hero/code-bracket
    url: "https://github.com/songlab-cal/peint-paper"
  - type: custom
    label: Data & Models
    icon: hero/circle-stack
    url: "https://doi.org/10.5281/zenodo.23315010"
  - type: custom
    label: Press
    icon: hero/newspaper
    url: "https://innovativegenomics.org/news/ai-model-peint-protein-evolution/"
  - type: preprint
    url: "https://www.biorxiv.org/content/10.64898/2026.02.19.706898v1"

image:
  caption: ''
  focal_point: ''
  preview_only: false

projects: []
slides: ""
---
