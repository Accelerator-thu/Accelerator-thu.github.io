---
title: 'REPORTER Benchmarks Genomic Representations against Regulatory Activity Experiments'

# Authors
authors:
  - Carlos Albors*
  - Yufan Cao
  - Jianan Canal Li
  - Fanding Zhou
  - Stephen Z. Lu
  - Michael Moubarak
  - Kohei Sanno
  - Chengzhong Ye
  - Kevin Zhu
  - Yun S. Song*
# Shown under the author list in the publications list.
author_footnote: '* Corresponding authors'

date: '2027-04-01T00:00:00Z'

# Schedule page publish date (NOT publication's date).
publishDate: '2026-12-17T00:00:00Z'

# Publication type.
publication_types: ['paper-conference']

# Publication name and optional abbreviated publication name.
publication: In *The Fifteenth International Conference on Learning Representations (ICLR 2027)*
publication_short: In *ICLR 2027*

abstract: |
  Pretraining is increasingly being used to improve the performance of models of genomic sequence, but assessing whether pretrained representations broadly capture sequences' gene-regulatory functions remains a challenge. Here, we introduce REPORTER, a set of 22 transfer-learning tasks that we use to evaluate several genomic language models (gLMs) and AlphaGenome—a leading functional-genomics model—as pretrained backbones. Our task data are curated from 14 publicly available massively parallel reporter assay experiments that altogether screened over 2.5 million DNA sequences from across the tree of life for transcriptional, splicing, or UTR-mediated regulatory activity. We find that the best gLMs outperform models trained from scratch on all 22 tasks and lead on tasks assessing 5′ UTR-regulated translation and splicing, but fall short of AlphaGenome on four of five tasks assessing mammalian transcription. Among gLMs, no single model dominates: Evo 2 leads on prokaryotic and several human tasks, PlantCAD2 on most plant tasks, and ArGamba—a gLM that also predicts evolutionary conservation—on our human 3′ UTR and mouse tasks, while SpeciesLM—a relatively small model trained on only fungal sequences—has a considerable lead over other gLMs on our yeast task. Our results provide empirical insight into pretraining, backbone selection, and transfer learning. Looking ahead, REPORTER can serve model developers as a standard benchmark and design target.

# Summary. An optional shortened abstract.
summary: A benchmark of 22 transfer-learning tasks from 14 massively parallel reporter assays, testing whether genomic language models and AlphaGenome capture gene-regulatory function.

tags:
  - Genomic Language Models
  - Benchmarks
  - Gene Regulation
  - Transfer Learning
  - Evolution & Sequence Modeling

featured: true
layout: redirect
redirect_url: "https://openreview.net/forum?id=q1gu1Lfrx0"

links:
  - type: preprint
    label: OpenReview
    url: https://openreview.net/forum?id=q1gu1Lfrx0

image:
  caption: ''
  focal_point: ''
  preview_only: false

projects: []
slides: ""
---
