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