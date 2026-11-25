![GWASphere logo](https://github.com/EuracBiomedicalResearch/GWASphere/blob/main/master/www/gwasphere_about.png)
Welcome to the GWASphere wiki!

**GWASphere** is a unified, fully automated and privacy-first platform for end-to-end GWAS analysis. Easy setup, one-click execution and interactive results exploration.

---
# Table of contents:

1. [Home](Home)
2. [Software requirements & Installation](Software-requirements-&-Installation)
3. [How to run GWASphere](How-to-run-GWASphere)
4. [Illustrated pipeline overview](Illustrated-pipeline-overview)
5. [Demo](Demo)

---
## What inspired GWASphere?

Genome-Wide Association Studies (GWAS) are powerful tools for identifying genetic variants associated with complex traits and diseases. However, performing a complete GWAS analysis is often a **complex** and **time-consuming process**, requiring multiple tools, dependencies, computational resources, and considerable technical expertise.

GWASphere was created with the goal of making this process more accessible, streamlined, and reproducible.

The idea behind GWASphere was to bring together the different stages of a GWAS analysis into a **single platform**. Rather than requiring users to manually configure and run multiple independent tools, GWASphere provides a unified workflow that combines GWAS execution, downstream analyses, and interactive results exploration.

GWASphere combines three modules in a single Shiny interface:

| Module | What it does |
|--------|-------------|
| **Run GWAS** | Configure and launch [nf-gwas](https://github.com/genepi/nf-gwas) (REGENIE) via a graphical interface |
| **Post-GWAS analysis** | Automated downstream pipeline: LD clumping & locus definition, GWAS Catalog novelty check, functional variant annotation (SnpEff), gene-based analysis (MAGMA), PubMed literature search, regional association plots |
| **Explore Results** | Interactive viewer with multi-dataset comparison, cross-trait overlap, AI-generated insights, and HTML report export |

Another important motivation was to **simplify** the interaction with high-performance computing (HPC) environments. By providing a web-based graphical interface, users can configure analyses, select input files, and explore results without having to interact directly with multiple command-line tools.

Finally, GWASphere was designed **privacy-first**: all analyses and data processing are performed within the user's own computational environment, while optional AI-powered reports can provide additional insights into the results without requiring sensitive data to be sent to external services.

## Where to begin?

Are you new to GWASphere and interested in trying it out? 

You can start by checking the [software requirements](Software-requirements-&-Installation) and the [installation](Software-requirements-&-Installation) Pages.

After that, you can read the documentation on [how to run GWASphere](How-to-run-GWASphere) and look at the [illustrated pipeline](Illustrated-pipeline-overview).

Finally, if you want to test GWASphere, you can generate a synthetic dataset using the [Synthetic Genomics Portal](https://syntheticdata.gm.eurac.edu/) and follow the [Step-by-Step tutorial](Demo).

