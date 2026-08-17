# Foundations of Computer Vision — Persian Edition

A structured Persian LaTeX edition of **Foundations of Computer Vision**, by **Antonio Torralba, Phillip Isola, and William T. Freeman**.

## Overview

This repository contains a Persian typeset edition of *Foundations of Computer Vision*, developed as a structured and reproducible LaTeX project.

The project aims to make the material accessible to Persian-speaking students and researchers while preserving the mathematical structure, technical terminology, figures, references, cross-references, and overall organization of the original work.

Rather than treating the material as a simple text conversion, the project is organized as a complete academic document-production workflow using **XeLaTeX**, with an emphasis on consistency, maintainability, and reproducibility.

## Book

**Title:** *Foundations of Computer Vision*
**Authors:** Antonio Torralba, Phillip Isola, William T. Freeman

The book provides a comprehensive foundation in computer vision, covering the mathematical, computational, and conceptual principles underlying modern visual perception and image understanding.

## Project Goals

The main goals of this project are:

* Developing a high-quality Persian typesetting workflow for a technical computer vision text.
* Preserving mathematical notation and technical meaning across languages.
* Maintaining consistent terminology throughout the document.
* Structuring chapters, figures, references, and cross-references in a maintainable LaTeX architecture.
* Building a reproducible document-generation workflow using XeLaTeX.
* Creating a foundation that can be extended systematically as additional chapters are completed.
* Making the resulting material useful for Persian-speaking students and researchers studying computer vision.

## Repository Structure

```
foundations-of-computer-vision-fa/
│
├── main.tex
├── preface.tex
├── README.md
├── LICENSE
│
├── chapters/
│   ├── chapter01.tex
│   ├── chapter02.tex
│   └── ...
│
├── figures/
│   ├── chapter01/
│   ├── chapter02/
│   └── ...
│
├── bibliography/
│   └── ...
│
└── output/
    └── foundations-of-computer-vision-fa.pdf
```

## Technical Stack

The project is built primarily with:

* **XeLaTeX**
* **LaTeX**
* **XePersian**
* **BibTeX**
* **Python** for auxiliary document-processing tasks
* Structured figure and bibliography management

The document is designed to support Persian text alongside mathematical notation, Latin terminology, scientific references, and technical figures.

## Document Architecture

The source is organized into independent components so that individual chapters can be developed and maintained separately.

For example:

```
\input{chapters/chapter01}
```

This structure makes it possible to expand the project chapter by chapter without turning the main document into a single large source file.

Figures are also organized independently by chapter to keep the repository navigable as the project grows.

## Mathematical and Technical Typesetting

Special attention is given to the interaction between Persian text and mathematical content.

The project preserves:

* Mathematical notation
* Equations
* Symbols and variables
* Scientific terminology
* Figure references
* Table references
* Chapter and section numbering
* Bibliographic citations
* Internal cross-references

The goal is to maintain the structure expected from a technical academic text rather than treating the material as ordinary prose.

## References and Citations

References are maintained separately from the chapter source files.

Citation keys and cross-references are organized systematically to facilitate:

* Consistent citation throughout the document
* Easier maintenance of references
* Future expansion of the bibliography
* Reproducible document compilation

## Reproducibility

The project is maintained as source-first academic work.

The LaTeX source files, figures, bibliography, and supporting scripts are organized so that the document can be regenerated from the repository rather than relying solely on a pre-generated PDF.

Generated auxiliary files such as `.aux`, `.log`, `.toc`, `.out`, and `.synctex.gz` are excluded from version control.

## Current Status

The project is under active development.

Current work includes:

* Persian LaTeX document infrastructure
* Chapter organization
* Mathematical typesetting
* Figure integration
* Bibliography management
* Citation and cross-reference consistency
* Progressive development of the Persian edition

Additional chapters and refinements will be added progressively.

## Why This Project

Computer vision combines mathematics, geometry, probability, optimization, image processing, machine learning, and computational methods.

Developing a technical Persian edition of a comprehensive computer vision text provides an opportunity to work simultaneously on:

* Computer vision fundamentals
* Mathematical communication
* Scientific typesetting
* Technical terminology
* Bibliographic organization
* Reproducible research-oriented workflows

The project is therefore intended not only as a Persian-language resource, but also as a structured technical exercise in organizing and maintaining a substantial scientific document.

## Author Attribution

The original work is authored by:

* **Antonio Torralba**
* **Phillip Isola**
* **William T. Freeman**

All original intellectual contributions, concepts, terminology, figures, and material remain attributed to their respective authors and rights holders.

This repository represents a Persian-language typesetting and translation project and does not claim authorship of the original work.

## License and Copyright

The original book and its contents are subject to their respective copyright and licensing terms.

This repository should be understood in accordance with the rights and permissions applicable to the original work.

Where applicable, attribution is provided to the original authors and source material.

## Project Philosophy

> Build the source carefully, preserve the mathematics, document the structure, and make the result reproducible.

This project follows a source-first approach in which the LaTeX source, organization of scientific material, references, and document-generation process are treated as first-class components of the work.

---

**Foundations of Computer Vision — Persian Edition**

*Antonio Torralba · Phillip Isola · William T. Freeman*
