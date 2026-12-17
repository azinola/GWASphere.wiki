![GWASphere logo](https://github.com/EuracBiomedicalResearch/GWASphere/blob/main/master/www/gwasphere_about.png)
Welcome to the GWASphere wiki!

**GWASphere** is a unified, fully automated and privacy-first platform for end-to-end GWAS analysis. Easy setup, one-click execution and interactive results exploration.

## Graphical visualization of the GWASphere workflow:
![GWASphere workflow](https://github.com/EuracBiomedicalResearch/GWASphere/blob/main/master/www/gwasphere_workflow.png)

---
# Table of contents:

1. [Introduction](#What-inspired-GWASphere?)
2. [Software requirements](#Pre-requisites)
3. [Installation](#Installation)
4. [How to run GWASphere](#Input-data-format)
5. [Tutorial](#Tutorial-GWASphere-analysis)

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

You can start by checking the [software requirements](#Pre-requisites) and the [installation](#Installation) Pages.

After that, you can read the documentation on [how to run GWASphere](#Input-data-format) and look at the [illustrated pipeline](#Graphical-visualization-of-the-GWASphere-workflow).

Finally, if you want to test GWASphere, you can generate a synthetic dataset using the [Synthetic Genomics Portal](https://syntheticdata.gm.eurac.edu/) and follow the [Step-by-Step tutorial](#Tutorial-GWASphere-analysis).

---
## Pre-requisites:

To perform the analysis, GWASphere needs:

- **[Conda](https://www.anaconda.com/download)** (Miniconda or Anaconda)
- **[Singularity](https://docs.sylabs.io/guides/latest/user-guide/)** (to download the tools image)
- **[Java 21+](https://www.java.com/en/download/)** and **[Nextflow](https://www.nextflow.io/docs/latest/install.html)**

---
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

You're all set! Head over to the [Tutorial](#Tutorial-GWASphere-analysis) to see GWASphere in action and learn how to run your first analysis!

---
## Input data format

### Genotype files

GWASphere / nf-gwas requires two sets of genotype files:

| Parameter | Format | Description |
|-----------|--------|-------------|
| `genotypes_prediction` | PLINK `.bed/.bim/.fam` (single merged file) | Array genotypes — used by REGENIE step 1 to fit the null model |
| `genotypes_association` | VCF (`.vcf.gz`) or BGEN (`.bgen`) per chromosome | Imputed genotypes — used by REGENIE step 2 for association testing |

**Example:**
```
/path/to/array_genotypes.bed
/path/to/array_genotypes.bim
/path/to/aarray_genotypes.fam

/path/to/imputed_chr1.vcf.gz
/path/to/imputed_chr2.vcf.gz
...
/path/to/imputed_chr22.vcf.gz
```

The `gwasphere/tutorial` directory contains two scripts, `create_plink_files.sh` and `create_pheno_regenie.sh`, which prepare the input files in the format required by REGENIE. Instructions on how to use these scripts can be found in the [Tutorial section](#Tutorial-GWASphere-analysis).

### Phenotype file

Tab- or space-separated, with a header. The first two columns must be `FID` and `IID` (matching the genotype `.fam` file), followed by one column per trait. Missing values should be coded as `NA`.


```
FID    IID    bmi     height  sbp
1001   1001   24.5    172.3   120
1002   1002   NA      165.1   118
1003   1003   27.1    180.0   135
```

### Covariate file

Same format as the phenotype file — `FID`, `IID`, then one column per covariate.

```
FID    IID    age   sex   PC1       PC2       PC3
1001   1001   45    1     0.0023   -0.0011    0.0005
1002   1002   52    2    -0.0014    0.0032   -0.0009
1003   1003   38    1     0.0041    0.0017    0.0012
```

> **Tip:** `FID` and `IID` can be the same value if you do not use family structure. 

---

## Launch the analysis

To launch the analysis, submit the `run.sh` script in the directory `master/`:

```bash
sbatch master/run.sh
```

Then open an SSH tunnel from your local machine:

```bash
# Find the compute node
squeue -u $USER

# Open tunnel
ssh -L 3838:COMPUTE_NODE:3838 username@login_node
```

Open **http://localhost:3838** in your browser.

---
## Tutorial GWASphere analysis

### Generate the dataset:

If you do not have a dataset available, you can generate and download a synthetic dataset using the [Synthetic Genomics Portal](https://syntheticdata.gm.eurac.edu/).

The portal allows you to customize your dataset by selecting:

| Trait | |
|---------|---------|
| **Population** | EUR, EAS, CSA, AFR, AM|
| **Sample size** | from 1.000 up to 2.000.000 |
| **Phenotype** | Height, BMI, HDL cholesterol, Diastolic Blood Pressure (DBP), Triglyceride levels, Body weight, Heart rate, Alcohol consumption, HbA1c and Lymphocyte count |

For this tutorial, the following parameters have been selected:
* Population: EUR
* Sample size: 10.000
* Phenotype: Height, BMI and Triglyceride levels

> **Recomendation**: We recommend selecting at least three phenotype variables to ensure a more comprehensive tutorial experience.

### Download the dataset:

Selecting the options indicated in the section before, go to the Download panel and select `Download SFTP script` in the directory `gwasphere/tutorial-EUR/vcf`, this is the file that contains the commands needed to retrieve the selected chromosome-level VCF files.

After, run the following commands that will create a directory called `vcf/` inside `tutorial-EUR/`, where all VCF will be downloaded and stored:

```bash
mkdir tutorial-EUR/vcf/
cd tutorial-EUR/vcf/
sftp -o "BatchMode=no" -b  synthetic_EUR_N10000_sftp.txt sftp2372@sftp.gm.eurac.edu
```

> The file `synthetic_EUR_N10000_sftp.txt` represents the population (EUR) and sample size (10.000) selected, so if you chose different parameters, modify the script accordingly.

### Verify the integrity:

To verify that the VCF files have been downloaded correctly and are not corrupted, also download the SHA-256 checksum file (`Download HSA-256 checksum`) and place it in the same directory as the VCF files (`tutorial/vcf/`).

Then, run the following command from that directory:

```bash
sha256sum -c synthetic_EUR_N10000_SHA256SUMS.txt
```

If the files have been downloaded successfully and their contents match the expected checksums, the command will return OK for each file.

### Download the phenotype:

For each selected phenotype, navigate to the `Phenotypes` section and click on `Download phenotype` to download the corresponding phenotype file.
Save the downloaded file in the `tutorial/` directory.

At the end you should have three files:
* syn_rel1_chr.pheno1 (phenotype Height)
* syn_rel1_chr.pheno2 (phenotype BMI)
* syn_rel1_chr.pheno5 (phenotype Triglyceride levels)

### Generate the PLINK files:

To generate the PLINK files, you **must** modify this part of the script create_plink_files.sh:

```
#SBATCH --partition=YOUR_PARTITION
```

After submit the job:

```bash
sbatch create_plink_files.sh
```

### Generate the phenotype file:

To generate the phenotype file in a format recognized be REGENIE, execute the script create_pheno_regenie.sh:

```bash
bash create_pheno_regenie.sh
```

This step will generate a file called `phenotype.txt` present in `gwasphere/`.

### Launch interface:

To launch the web interface, submit the script `gwasphere/master/run.sh`:

```bash
sbatch ../master/run.sh
```

This will start the job, to access the web portal, perform the tunneling by identifying the node on which the job is running:

```bash
squeue -u $USER
```

And perform the tunneling on your local machine:

```bash
ssh -L 3838:COMPUTE_NODE:3838 username@login_node
```

At this point, open **http://localhost:3838** in your browser.

### Set the parameters for the analysis

#### Section General
When you access the web interface, in the section `General` specify:
* Output directory: set the path and name of the output directory (`/path/to/gwasphere/tutorial-EUR/output-gwas`)
* Project name: write the name of the project (default my_project)
* Partition: specify the name of the partition on which the job will run
* Association build: Specify the genome reference you want to use (in this tutorial we will use hg38)
> Tip: if you insert your email, you will receive (by default) an email when the job starts, fails or ends (you can change it by choosing the specific parameters)

#### Section Genotypes specify

For this section, we need to download the rsID file for annotation. In the directory `gwasphere/tutorial-EUR/` run the following command:

```bash
wget https://resources.pheweb.org/rsids-v154-hg38.tsv.gz -O rsids-v154-hg38.tsv.gz
echo -e "CHROM	POS	RSID	REF	ALT" | bgzip -c > rsids-v154-hg38.index.gz
zcat rsids-v154-hg38.tsv.gz | bgzip -c >> rsids-v154-hg38.index.gz
tabix -s1 -b2 -e2 -S1 rsids-v154-hg38.index.gz
```

This will produce the final file `rsids-v154-hg38.index.gz` which is the annotation file used for the GWAS analysis.

> For this tutorial we will use version hg38, but if you prefer, you can modify and use hg19

Then, specify these parameters:

* Array genotypes: where the single-merged PLINK files are stored (`/path/to/gwasphere/tutorial-EUR/plink/syn_rel1_all{.bed,.bim,.fam}`)
* Imputed genotypes: where the VCF for each chromosome are stored (`/path/to/gwasphere/tutorial-EUR/vcf/sym_rell_chr-*.vcf.gz`)
* rsID file for annotation: path where the file rsids format .index.gz was stored (`/path/to/gwasphere/tutorial-EUR/rsids-v154-hg38.index.gz`)

#### Section Phenotypes & Covariates

In this section you will need to check `Use existing path` and specify the path to the file containing the phenotype (`/path/to/gwasphere/tutorial-EUR/phenotype.txt`).

Then in the section `List of phenotypes`, select all the phenotypes downloaded (for this tutorial: BMI, HDL, DBP).

Then to check if all files are correct, select `Validate inputs`, if all the file paths were correct, it will produce a summary of the analysis, reporting:
* Genotypes: How many individuals there are (in this case 10.000)
* Phenotypes: how many phenotype are present (in this case 10.000 because each individual has an associated phenotype)
* Final N for analysis: final sample number for the analysis (in this case 10.000).

After, you are ready to submit your first GWASphere analysis, press the `Run pipeline` green button and you are set, the pipeline will launch the analysis on your cluster!

To see your job running on the cluster, search for the NAME my_project when doing:

```bash
squeue -u $USER
```

> It may take up to 5 minutes to appear the job on the cluster, so if after pressing the button Run pipeline, you do not see a green pop-up confirming the jobID, wait before submitting another job.

### Post-GWAS analysis:

When the analysis is complete, if you have selected the option, you will receive an email reporting the job as COMPLETED.

To perform the post-GWAS analysis, select the Run post-GWAS analysis tab on the [***localhost***](http://localhost:3838/) and indicate:

Regenie results directory: `/path/to/gwasphere/tutorial-EUR/output-gwas`
Post GWAS output directory: `/path/to/gwasphere/tutorial-EUR/output-post-gwas`
PLINK reference file prefix: `/path/to/gwasphere/tutorial-EUR/plink/syn_rel1_all`

Set on `Run MAGMA` and `Run Novelty/GWAS Catalog + PubMed`, validate the parameters and start the post-GWAS analysis!

> Note: when providing multiple traits, the interface accepts different file formats (.csv, .tsv, .xlsx and .txt), these files must contain at least two columns named EFO_ID (the EFO_ID of the trait) and trait (is the name of the regenie.gz file), otherwise the analysis will fail.

> Tip: during the validation step there are three possible colours: 
*<span style="display:inline-block; width:12px; height:12px; background-color:#155724; border:1px solid #000;"></span> The input is valid
*<span style="display:inline-block; width:12px; height:12px; background-color:#856404; border:1px solid #000;"></span> The input is valid, but the output may already be present (for example the post-GWAS was already run and the output directory is present)
*<span style="display:inline-block; width:12px; height:12px; background-color:#721c24; border:1px solid #000;"></span> The input is invalid and the analysis will fail


