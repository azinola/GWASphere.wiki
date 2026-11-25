## Pre-requisites:

To perform the analysis, GWASphere needs:

- **Conda** (Miniconda or Anaconda)
- **Singularity** (to download the tools image)
- **Java 21+** and **Nextflow** → [install](https://www.nextflow.io/docs/latest/install.html)

## Installation:

### 1. Clone the repository

Clone the repository in the desired directory:

```bash
git clone https://github.com/euracbiomedicalresearch/gwasphere
cd gwasphere
```

### 2. Create the conda environment

This step will generate the conda environment called gwasphere, with R, python and all required packages:

```bash
conda env create -f environment.yml
```

On some clusters the process may take up to hours to generate the conda environment, so consider using mamba instead of conda.

### 3. Download reference tools

From inside the directory gwasphere, create a directory in `$HOME` called `gwasphere_tools/` and Download MAGNA, SnpEff, GWAS Catalog and reference files.

```bash
singularity pull gwasphere_tools.sif docker://ghcr.io/euracbiomedicalresearch/gwasphere-tools:latest
singularity exec gwasphere_tools.sif cp -r /gwasphere_tools $HOME/
```

#### Bundled tool versions

Tool and reference database versions are recorded in:

```
$HOME/gwasphere_tools/versions.txt
```

To update any tool or reference file, replace it in `$HOME/gwasphere_tools/`.

**nf-gwas:** v1.0.11 (auto-downloaded by Nextflow at first run from [github.com/genepi/gwas-regenie](https://github.com/genepi/gwas-regenie))

---

### 4. Set up Ollama (optional — AI reports only)

Optionally, it is possible to download and configure a local LLM using [Ollama](https://ollama.com/) to enable AI-powered report generation.

```bash
# Edit setup_ollama.sh with your SLURM partition, then:
sbatch setup_ollama.sh
```

>**Note**: The use of a GPU is strongly recommended to ensure reasonable report generation times. Running the model on a CPU is also possible, but the generation process may take considerably longer, depending on the model size and available hardware.

>**Warning**: AI-generated reports should always be reviewed carefully. LLMs can produce inaccurate information, misleading interpretations, or hallucinations. Therefore, AI-generated results should not be considered fully reliable without human verification.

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