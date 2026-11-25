![GWASphere logo](https://github.com/EuracBiomedicalResearch/GWASphere/blob/main/master/www/gwasphere_about.png)
Welcome to the GWASphere wiki!

**GWASphere** is a unified, fully automated and privacy-first platform for end-to-end GWAS analysis. Easy setup, one-click execution and interactive results exploration.

---
# Table of contents:

1. [Introduction](#What-inspired-GWASphere?)
2. [Software requirements](#Software-requirements-&-Installation)
3. [Installation](#Installation)
3. [How to run GWASphere](#How-to-run-GWASphere)
4. [Illustrated pipeline overview](#Illustrated-pipeline-overview)
5. [Demo](#Demo)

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

---
## Pre-requisites:

To perform the analysis, GWASphere needs:

- **[Conda](https://www.anaconda.com/download)** (Miniconda or Anaconda)
- **[Singularity](https://docs.sylabs.io/guides/latest/user-guide/)** (to download the tools image)
- **[Java 21+](https://www.java.com/en/download/)** and **[Nextflow](https://www.nextflow.io/docs/latest/install.html)**

## Installation:

### 1. Clone the repository

Clone the repository in the desired directory:

```bash
git clone https://github.com/euracbiomedicalresearch/gwasphere
cd gwasphere
```

### 2. Create the conda environment

```bash
conda env create -f environment.yml
```

This step will generate the conda environment called `gwasphere`, containing R, python and all required packages.

> On some clusters, creating the Conda environment may take hours. To significantly speed up the process, consider using Mamba instead of Conda.

### 3. Download reference tools

```bash
singularity pull gwasphere_tools.sif docker://ghcr.io/euracbiomedicalresearch/gwasphere-tools:latest
singularity exec gwasphere_tools.sif cp -r /gwasphere_tools $HOME/
```

This step creates the directory `$HOME/gwasphere_tools/` and downloads MAGMA, SnpEff, GWAS Catalog and reference files.

#### Bundled tool versions

Tool and reference database versions are recorded in:

```
$HOME/gwasphere_tools/versions.txt
```

To update any tool or reference file, replace it in `$HOME/gwasphere_tools/`.

**nf-gwas:** v1.0.11 (automatically downloaded by Nextflow from [github.com/genepi/gwas-regenie](https://github.com/genepi/gwas-regenie) during the first execution)

---

### 4. Set up Ollama (optional — AI reports only)

Optionally, it is possible to download and configure a local LLM using [Ollama](https://ollama.com/) to enable AI-powered report generation.

```bash
# Edit setup_ollama.sh with your SLURM partition, then:
sbatch setup_ollama.sh
```

>**Note**: The use of a GPU is strongly recommended to ensure reasonable report generation times. Running the model on a CPU is also possible, but the generation process may take considerably longer, depending on the model size and available hardware.

>**Warning**: AI-generated reports should always be reviewed carefully. LLMs can hallucinate, therefore, AI-generated results should **not** be considered fully reliable without human verification.

### 5. Configure the launch script

Open `master/run.sh` and edit the following — these are the only settings you **must** change:

```bash
# SLURM settings — always edit these
#SBATCH --partition=YOUR_PARTITION
#SBATCH --nodelist=YOUR_COMPUTE_NODE
#SBATCH --output=/your/path/gwasphere_%j.out
#SBATCH --error=/your/path/gwasphere_%j.err

# Path to the GWASphere repository — always edit this
export GWASPHERE_BASE_DIR="/path/to/gwasphere"

# Java — edit if 'java' is not in your PATH
export NXF_JAVA_HOME="/path/to/java/"
# Nextflow — edit if 'nextflow' is not in your PATH
export NEXTFLOW_BIN="/path/to/nextflow"

# Edit if you want a different port (default: 3838):
# PORT=4242

# Edit if you want a different port (default: 3838):
# PORT=4242
```

> All other paths default to `$HOME/gwasphere_tools` — no changes needed if you followed the setup steps above.

> **Port:** If you change `PORT`, update the SSH tunnel command accordingly.

You're all set! Head over to the [Tutorial](Demo) to see GWASphere in action and learn how to run your first analysis!

