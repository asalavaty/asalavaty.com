
# Adrian Salavaty

### Personal academic and research website

[![Website](https://img.shields.io/badge/Website-asalavaty.com-2563eb?style=flat-square&logo=google-chrome&logoColor=white)](https://asalavaty.com/)
[![Netlify
Status](https://api.netlify.com/api/v1/badges/fc154ae1-8795-4b2b-b04d-5704f3d5f4b1/deploy-status)](https://app.netlify.com/sites/asalavaty/deploys)
[![Hugo](https://img.shields.io/badge/Hugo-Academic-ff4088?style=flat-square&logo=hugo&logoColor=white)](https://gohugo.io/)
[![R](https://img.shields.io/badge/R-blogdown-276DC3?style=flat-square&logo=r&logoColor=white)](https://bookdown.org/yihui/blogdown/)

This repository contains the source code and content for
**[asalavaty.com](https://asalavaty.com/)**, my personal academic and
research website.

The site presents my research, scientific software and methods,
publications, professional experience, recognition, talks, and selected
interactive resources, with a particular focus on computational biology,
single-cell genomics, cancer research, and bioinformatics.

------------------------------------------------------------------------

## Website highlights

- **Research profile** and current scientific focus
- **Research software and methods**, including CelliVerse, ClustoCell,
  ExIR, and related tools
- **Selected publications and preprints**
- **Professional experience, recognition, and funding**
- **Talks and scientific activities**
- **Interactive web resources and software demonstrations**
- Responsive **desktop/mobile** layout and **dark mode**

------------------------------------------------------------------------

## Technology

The website is built with:

- [R](https://www.r-project.org/) and
  [blogdown](https://github.com/rstudio/blogdown)
- [Hugo](https://gohugo.io/)
- [Wowchemy](https://wowchemy.com/) / Hugo Academic
- Custom SCSS, layouts, and content components
- [Netlify](https://www.netlify.com/) for deployment

------------------------------------------------------------------------

## Local development

Open the project in RStudio or Positron and run:

``` r
blogdown::serve_site()
```

The local Hugo development server will start and automatically rebuild
the site as files are edited.

For a clean production build:

``` r
blogdown::build_site()
```

If needed, stop the local server with:

``` r
blogdown::stop_server()
```

------------------------------------------------------------------------

## Main project structure

``` text
.
├── assets/          # Custom SCSS and processed assets
├── config/          # Hugo and site configuration
├── content/         # Homepage sections, publications, projects, talks, etc.
├── data/            # Site theme and supporting data
├── layouts/         # Custom Hugo/Wowchemy templates
├── static/          # Static files, downloads, widgets, and other resources
├── themes/          # Hugo Academic / Wowchemy theme
└── netlify.toml     # Netlify deployment configuration
```

------------------------------------------------------------------------

## Deployment

The production website is deployed through **Netlify**.

Changes pushed to the connected repository are built and deployed
automatically. The deployment status is shown by the Netlify badge at
the top of this README.

**Live site:** <https://asalavaty.com/>

------------------------------------------------------------------------

## License and reuse

Website content, publications, images, and project-specific materials
remain subject to their respective copyright and licensing terms.
Open-source software linked from this website is governed by the license
provided in each corresponding repository.
