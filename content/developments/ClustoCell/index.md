---
date: "2026-05-24T00:00:00Z"
external_link: ""
image:
  caption: ""
  focal_point: Smart
links:
- icon: github
  icon_pack: fab
  name: CelliVerse GitHub
  url: https://github.com/asalavaty/celliverse
- icon: globe
  icon_pack: fas
  name: Package Documentation
  url: https://asalavaty.github.io/celliverse/
- icon: desktop
  icon_pack: fas
  name: Interactive Explorer
  url: /widgets/CelliVerse.html
summary: A reference-independent framework for resolving cell types and states from single-cell transcriptomes using cell-intrinsic expression organisation.
tags:
- Featured
- Single-cell Omics
- Graph-based Model
- Clustering
- Marker Discovery
- Cell Type Annotation
- R Package
title: ClustoCell
url_code: "https://github.com/asalavaty/celliverse"
url_pdf: ""
url_slides: ""
url_video: ""
show_date: false
---

## Overview

ClustoCell is a reference-independent framework for resolving cell types and states from single-cell transcriptomes by modelling cellular relationships using cell-intrinsic expression organisation rather than relying on global transcriptional variance or external reference labels.

ClustoCell stratifies expression within each cell and uses this structure to build cell-similarity graphs, identify biologically coherent populations, discover cluster-specific markers and optionally resolve sub-clusters. It is implemented in the **CelliVerse** R package and is designed to support the recovery of stable cellular communities, rare or transitional states, and malignant versus non-malignant populations.

Beyond clustering, the broader CelliVerse workflow connects ClustoCell results to marker assessment, feature selection and cell type annotation, including annotation with CelliVerse MarkerDB.
