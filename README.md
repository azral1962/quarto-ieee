# quarto-ieee

Quarto PDF format extension (`ieee-pdf`) and sample project built on top of the official IEEE **IEEEtran** (`v1.8b`) LaTeX class for IEEE Journals, Transactions, Conferences, and Technical Notes.

## Installation

**Start a new article from the template** (copies `template.qmd`, `references.bib`, `images/` and the extension):

```bash
quarto use template azral1962/quarto-ieee
```

**Add the format to an existing project:**

```bash
quarto add azral1962/quarto-ieee
```

Then set the format in your document YAML:

```yaml
format: ieee-pdf
```

## Project Structure

```text
quarto-ieee/
├── _extensions/
│   └── ieee/
│       ├── _extension.yml        # Quarto format definition (ieee-pdf)
│       ├── IEEEtran.cls          # Official IEEEtran v1.8b LaTeX class
│       ├── ieee-header.tex       # IEEE packages & Quarto compatibility setup
│       ├── ieee.lua              # Pre-Quarto Lua filter (auto IEEEPARstart drop cap & mode detection)
│       ├── ieee-post.lua         # Post-Quarto Lua filter (IEEE tabular conversion & \eqref)
│       └── partials/
│           ├── biblio-config.tex # Natbib IEEEtran (numbers,sort&compress) & BibLaTeX config
│           ├── title.tex         # Title, authors, membership, \thanks, \markboth, \IEEEpubid
│           ├── before-body.tex   # \maketitle, abstract, IEEEkeywords
│           └── after-body.tex    # Optional \balance & author biographies
├── images/
│   └── fig1.png                  # Sample figure / biography photo
├── _quarto.yml                   # Quarto project configuration
├── template.qmd                  # Complete sample IEEE journal article in Quarto
├── references.bib                # Sample BibTeX bibliography
├── LICENSE
└── README.md
```

## Prerequisites

- [Quarto](https://quarto.org/) (`>= 1.4.0`)
- A LaTeX distribution such as TeX Live or TinyTeX (`pdflatex` + `bibtex` + `IEEEtran.bst`)

## Quick Start

Render the sample article to an IEEE PDF:

```bash
quarto render template.qmd
```

Or render the whole project defined in `_quarto.yml`:

```bash
quarto render
```

## Supported YAML Options

```yaml
title: "Your Paper Title"
author:
  - name: "First Author"
    email: "first.author@example.edu"
    affiliations:
      - name: "Your Institution"
        city: "City"
        country: "Country"
    membership: "Member, IEEE" # Optional IEEE membership grade
    # thanks: "Custom footnote text." # Optional override for auto-generated \thanks
manuscript-note: "Manuscript received April 19, 2026; revised August 16, 2026."
running-head:
  left: "Journal Name, Vol. 14, No. 8, August 2026"
  right: "Author et al.: Short Title"
# pubid: "0000--0000/00\\$00.00~\\copyright~2026 IEEE"
abstract: |
  Your abstract text here.
keywords:
  - Keyword one
  - Keyword two
bibliography: references.bib
ieee-dropcap: true        # Automatically applies \IEEEPARstart to the first paragraph
balance-columns: false    # Set true to balance columns on the last page via \balance
biographies:
  - name: "First Author"
    photo: "images/fig1.png"
    text: "Author biography with photo."
  - name: "Second Author"
    text: "Author biography without photo."
format:
  ieee-pdf: default
```

## Switching Publication Modes

Override `classoption` under `format.ieee-pdf` to match the IEEE publication type:

```yaml
format:
  ieee-pdf:
    classoption:
      - conference          # Conference paper (auto-enables IEEE conference author blocks)
      # - 10pt,journal,compsoc  # Computer Society Journal
      # - journal,comsoc        # Communications Society Journal
      # - 9pt,technote          # Technical Note / Correspondence
```
