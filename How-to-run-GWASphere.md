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

The `gwasphere/tutorial` directory contains two scripts, `change_plink_files.sh` and `change_pheno.sh`, which prepare the input files in the format required by REGENIE. Instructions on how to use these scripts can be found in the [Tutorial section](Demo).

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

## Launch the anlaysis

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