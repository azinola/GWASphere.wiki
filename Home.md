![GWASphere logo](https://github.com/EuracBiomedicalResearch/GWASphere/blob/main/master/www/gwasphere_about.png)
Welcome to the GWASphere wiki!

**GWASphere** is a unified, fully automated and privacy-first platform for end-to-end GWAS analysis. Easy setup, one-click execution and interactive results exploration.

## Graphical visualization of the GWASphere workflow:
![GWASphere workflow](https://github.com/EuracBiomedicalResearch/GWASphere/blob/main/master/www/gwasphere_workflow.png)

---
# Table of contents:

1. [Introduction](#What-inspired-GWASphere?)
2. [Privacy](#privacy)
2. [Software requirements](#Pre-requisites)
3. [Installation](#Installation)
4. [How to run GWASphere](#Input-data-format)
5. [Tutorial](#tutorial-your-first-gwasphere-analysis)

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

---

## Privacy

GWASphere runs entirely on your own computing infrastructure: genotypes, phenotypes, summary statistics and results never leave your cluster.

- **GWAS and post-GWAS analyses** (REGENIE, clumping, GWAS Catalog comparison, SnpEff, MAGMA, plots) run locally on the cluster, using reference files stored locally.
- **AI-assisted reports** use a large language model running locally through Ollama: no data is sent to external AI services.
- **The web interface** is protected by an access token created at every start and is reached through an SSH tunnel.

**The only exception is the optional PubMed search** (enabled with *Run Novelty / GWAS Catalog + PubMed*). To retrieve the literature, it sends to NCBI PubMed:

- the names of the genes near the lead SNPs;
- the trait name;
- the rsIDs of the lead SNPs.

No individual-level data and no summary statistics are sent. If your results are confidential (e.g. unpublished, or covered by a data access agreement), disable this option.

Software, containers and reference files (nf-gwas, the rsID file, the GWAS Catalog, MSigDB, GTEx, the Ollama model) are downloaded from the internet during installation or at the first run: these are downloads only, no data is uploaded.

---

## Where to begin?

Are you new to GWASphere and interested in trying it out? 

You can start by checking the [software requirements](#Pre-requisites) and the [installation](#Installation) Pages.

After that, you can read the documentation on [how to run GWASphere](#Input-data-format) and look at the [illustrated pipeline](#Graphical-visualization-of-the-GWASphere-workflow).

Finally, if you want to test GWASphere, you can generate a synthetic dataset using the [Synthetic Genomics Portal](https://syntheticdata.gm.eurac.edu/) and follow the [Step-by-Step tutorial](#tutorial-your-first-gwasphere-analysis).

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

> [!NOTE]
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

> [!NOTE]
> The use of a GPU is strongly recommended to ensure reasonable report generation times. Running the model on a CPU is also possible, but the generation process may take considerably longer, depending on the model size and available hardware.

> [!IMPORTANT]
> AI-generated reports should always be reviewed carefully. LLMs can hallucinate, therefore, AI-generated results should **not** be considered fully reliable without human verification.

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

> [!NOTE]
> All other paths default to `$HOME/gwasphere_tools` — no changes needed if you followed the setup steps above.
> **Port:** If you change `PORT`, update the SSH tunnel command accordingly.

You're all set! Head over to the [Tutorial](#tutorial-your-first-gwasphere-analysis) to see GWASphere in action and learn how to run your first analysis!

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

The `gwasphere/tutorial` directory contains two scripts, `create_plink_files.sh` and `create_pheno_regenie.sh`, which prepare the input files in the format required by REGENIE. Instructions on how to use these scripts can be found in the [Tutorial section](#tutorial-your-first-gwasphere-analysis).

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

> [!TIP]
> `FID` and `IID` can be the same value if you do not use family structure. 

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

To open the interface, use the address with the access token. It is printed in the job log (`out/`) and saved in the file `.gwasphere_token` in the directory from which you submitted `run.sh`:

```bash
cat .gwasphere_token
```

Copy the address (e.g. `http://localhost:3838/?token=...`) into your browser after opening the SSH tunnel.

---

## Tutorial: your first GWASphere analysis
 
This tutorial walks you through a complete GWASphere analysis on a synthetic dataset: from downloading the data, to running the GWAS, the post-GWAS analysis, and exploring the results.
 
All commands assume that you work inside a folder called `tutorial-EUR/` in the GWASphere directory:
 
```
gwasphere/
├── master/
└── tutorial-EUR/      <- tutorial working directory
    ├── vcf/           <- imputed genotypes (VCF, one file per chromosome)
    └── plink/         <- PLINK files created in step 4
```
 
```bash
mkdir -p gwasphere/tutorial-EUR
cd gwasphere/tutorial-EUR
```

---
 
### 1. Generate a synthetic dataset
 
If you do not have a dataset of your own, you can generate one with the [Synthetic Genomics Portal](https://syntheticdata.gm.eurac.edu/). The portal lets you choose:
 
| Option | Available values |
|---|---|
| **Population** | EUR, EAS, CSA, AFR, AM |
| **Sample size** | from 1,000 to 2,000,000 individuals |
| **Phenotypes** | Height, BMI, HDL cholesterol, diastolic blood pressure (DBP), triglyceride levels, body weight, heart rate, alcohol consumption, HbA1c, lymphocyte count |
 
For this tutorial we use:
 
- **Population:** EUR
- **Sample size:** 10,000
- **Phenotypes:** Height, BMI and triglyceride levels
 
> [!TIP]
> Select at least three phenotypes: several features of GWASphere (e.g. the combined Manhattan plot and the cross-trait overlap) are only meaningful with more than one trait.
 
### 2. Download the genotypes
 
In the **Download** panel of the portal, select **Download SFTP script**. The script contains the commands that retrieve one VCF file per chromosome. Save it in `tutorial-EUR/vcf/`, then run the SFTP command shown by the portal from that folder:
 
```bash
mkdir -p vcf
cd vcf
sftp -o "BatchMode=no" -b synthetic_EUR_N10000_sftp.txt <your_sftp_user>@sftp.gm.eurac.edu
```
 
> [!NOTE]
> The script name reflects the population and sample size you selected (here `EUR` and `N10000`). If you chose different options, use the name of your script.
 
#### Verify the download
 
To check that the VCF files are complete and not corrupted, also download the checksum file (**Download SHA-256 checksum**) into the same `vcf/` folder and run:
 
```bash
sha256sum -c synthetic_EUR_N10000_SHA256SUMS.txt
```
 
Every file should be reported as `OK`.
 
### 3. Download the phenotypes
 
For each selected phenotype, open the **Phenotypes** section of the portal, click **Download phenotype** and save the file in `tutorial-EUR/`. You should now have three files:
 
| File | Phenotype |
|---|---|
| `syn_rel1_chr.pheno1` | Height |
| `syn_rel1_chr.pheno2` | BMI |
| `syn_rel1_chr.pheno5` | Triglyceride levels |
 
### 4. Create the PLINK files
 
REGENIE fits its whole-genome model (step 1) on genotypes in PLINK format. Before submitting the script, set the SLURM partition of your cluster in `create_plink_files.sh`:
 
```bash
#SBATCH --partition=YOUR_PARTITION
```
 
Then submit it:
 
```bash
sbatch create_plink_files.sh
```
 
The merged PLINK files (`syn_rel1_all.bed/.bim/.fam`) are written to `tutorial-EUR/plink/`.
 
### 5. Create the phenotype file
 
Convert the downloaded phenotypes into the format required by REGENIE:
 
```bash
bash create_pheno_regenie.sh
```
 
This creates `tutorial-EUR/phenotype.txt`, with one column per trait.
 
### 6. Download the rsID annotation file
 
GWASphere uses this file to annotate the variants with their rsIDs. From `tutorial-EUR/`, run:
 
```bash
wget https://resources.pheweb.org/rsids-v154-hg38.tsv.gz -O rsids-v154-hg38.tsv.gz
echo -e "CHROM\tPOS\tRSID\tREF\tALT" | bgzip -c > rsids-v154-hg38.index.gz
zcat rsids-v154-hg38.tsv.gz | bgzip -c >> rsids-v154-hg38.index.gz
tabix -s1 -b2 -e2 -S1 rsids-v154-hg38.index.gz
```
 
This produces `rsids-v154-hg38.index.gz` and its index `rsids-v154-hg38.index.gz.tbi`. **Both** files are needed. `bgzip` and `tabix` are part of [htslib](https://github.com/samtools/htslib).

> [!NOTE]
> This tutorial uses the hg38 build. To use hg19, download the hg19 version of the file instead.
 
### 7. Launch the web interface
 
From `tutorial-EUR/`, submit the interface job:
 
```bash
sbatch ../master/run.sh
```
 
> [!TIP]
> GWASphere remembers the parameters of your last analysis in the folder from which you launch `run.sh`. If you relaunch the interface from `tutorial-EUR/`, the forms are pre-filled with the paths you used before.
 
Find the compute node on which the job is running (column `NODELIST`):
 
```bash
squeue -u $USER
```

Then, **on your local machine**, open an SSH tunnel to that node:
 
```bash
ssh -L 3838:COMPUTE_NODE:3838 username@login_node
```

and open the address saved in `.gwasphere_token` (e.g. `http://localhost:3838/?token=...`).
 
### 8. Run the GWAS
 
Open the **Run GWAS** tab and fill in the form.
 
#### General
 
| Field | Value |
|---|---|
| **Output directory** | `/path/to/gwasphere/tutorial-EUR/output-GWAS-EUR` |
| **Project name** | a name for the analysis (default: `my_project`) |
| **Partition** | the SLURM partition on which the job will run |
| **Association build** | `hg38` |
 
> [!TIP]
> Enter your email address to receive a notification from SLURM when the job starts (**BEGIN**), ends (**END**) or fails (**FAIL**). All three are selected by default: click a button to turn it off.
 
#### Genotypes
 
| Field | Value |
|---|---|
| **Array genotypes** (PLINK prefix) | `/path/to/gwasphere/tutorial-EUR/plink/syn_rel1_all{.bed,.bim,.fam}` |
| **Imputed genotypes** (VCF) | `/path/to/gwasphere/tutorial-EUR/vcf/syn_rel1_chr*.vcf.gz` |
| **rsID file for annotation** | `/path/to/gwasphere/tutorial-EUR/rsids-v154-hg38.index.gz` |
 
#### Phenotypes & Covariates
 
1. Select **Use existing path** and enter the phenotype file: `/path/to/gwasphere/tutorial-EUR/phenotype.txt`.
2. In **List of phenotypes**, select the three traits: Height, BMI and triglyceride levels.
 
#### Validate and run
 
Click **Validate inputs**. If all paths are correct, GWASphere shows a summary of the analysis:
 
- **Genotypes:** number of individuals in the PLINK files (here 10,000);
- **Phenotypes:** number of individuals with phenotype data (here 10,000);
- **Final N for analysis:** number of individuals included in the GWAS, i.e. those with both genotypes and phenotypes (here 10,000).
 
Then click the green **Run pipeline** button. A pop-up confirms the submission with the SLURM job ID. To follow the job on the cluster, look for the job named after your project (e.g. `my_project`):
 
```bash
squeue -u $USER
```
 
> [!IMPORTANT]
> Submitting the job can take up to 5 minutes. If no confirmation appears right after clicking **Run pipeline**, wait before clicking again, to avoid submitting the same analysis twice.
 
### 9. Run the post-GWAS analysis
 
When the GWAS has finished (if you entered your email, you receive a message with the status `COMPLETED`), open the **Run Post-GWAS analysis** tab and fill in:
 
| Field | Value |
|---|---|
| **REGENIE results directory** | `/path/to/gwasphere/tutorial-EUR/output-GWAS-EUR` |
| **Output directory** | `/path/to/gwasphere/tutorial-EUR/output-post-GWAS-EUR` |
| **PLINK reference file prefix** | `/path/to/gwasphere/tutorial-EUR/plink/syn_rel1_all` |
 
> [!NOTE]
> For the REGENIE results you can enter either the GWAS output directory or its `results/` subfolder: GWASphere finds the `.regenie.gz` files in both cases.
 
Enable **Run MAGMA** and **Run Novelty / GWAS Catalog + PubMed**.
 
For the novelty analysis, GWASphere must know which GWAS Catalog trait corresponds to each of your traits:
 
- **One trait:** enter its name **as written in the GWAS Catalog** in **Trait string** (e.g. `body mass index`, not `BMI`).
- **Several traits** (as in this tutorial): provide a **trait mapping file** in `.xlsx`, `.xls`, `.csv`, `.tsv` or `.txt` format with at least these two columns (other columns are ignored):
  - `trait`: the name of the `.regenie.gz` file without the extension (e.g. `BMI` for `BMI.regenie.gz`);
  - `EFO_ID`: the identifier of the trait in the GWAS Catalog (e.g. `EFO_0004340`; IDs such as `OBA_...` are also accepted).
 
  Example (`trait_map.csv`):
 
  ```
  trait,EFO_ID
  Height,OBA_VT0001253
  BMI,EFO_0007789
  Triglyceride,EFO_0004530
  ```
 
  The `trait` values must match the names of your `.regenie.gz` files. You can look up any ID at the [GWAS Catalog](https://www.ebi.ac.uk/gwas/home).
 
Click **Validate inputs** before launching. Each check is shown with a colour:
 
- 🟢 **valid**;
- 🟡 **warning**: the analysis can run, but check the message (e.g. the output directory already exists and results may be overwritten, or an optional file is missing and that step will be skipped);
- 🔴 **error**: the analysis would fail, fix the input before launching.
 
Then click **Launch downstream** to start the post-GWAS analysis.

> [!NOTE]
> The PubMed search is the only step that uses the internet: it sends gene names, the trait name and the rsIDs of the lead SNPs to NCBI PubMed (no individual-level data). See [Privacy](#privacy) for details.
 
### 10. Explore the results
 
When the post-GWAS analysis has finished, open the **Explore results** tab and enter the post-GWAS output directory (`/path/to/gwasphere/tutorial-EUR/output-post-GWAS-EUR`) to browse the results interactively, trait by trait, to generate the AI report and the final HTML report.

### 11. Compare traits and populations
 
GWASphere can show several traits and several datasets together, both in **Explore results** and in the HTML report.
 
#### Several traits in one dataset
 
When a dataset contains more than one trait, as in this tutorial, GWASphere compares the candidate SNPs of the different traits:
 
- in **Explore results**, open **Cross-trait overlap** in the side menu;
- in the HTML report, select **Cross-trait candidate SNP overlap** among the report sections.
 
This section reports how many candidate SNPs are shared between each pair of traits (e.g. Height and BMI), with the list of shared SNPs. Shared SNPs can point to loci with pleiotropic effects.
 
#### Several datasets: a second population
 
To compare populations, repeat the whole tutorial with the **EAS** population, keeping the same sample size (10,000) and the same phenotypes (Height, BMI and triglyceride levels). Use a separate working directory, for example `tutorial-EAS/`, and separate output directories (`output-GWAS-EAS`, `output-post-GWAS-EAS`), so that the results of the two populations are not mixed.
 
Then, in **Explore results**:
 
1. enter the post-GWAS output directory of the EUR analysis;
2. click **Add dataset** and enter the post-GWAS output directory of the EAS analysis;
3. open **Cross-dataset overlap** in the side menu.
 
This section reports, for each trait, how many candidate SNPs are shared between the two populations (e.g. Height in EUR vs Height in EAS), with the list of shared SNPs.
 
#### Include the comparisons in the HTML report
 
When generating the HTML report, select both datasets and the sections **Cross-trait candidate SNP overlap** and **Cross-dataset candidate SNP overlap**. The comparisons are shown at the end of the report, after the results of the individual traits, with the number of shared candidate SNPs between traits within each dataset and between the two populations for the same trait.