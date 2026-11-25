## Dataset generation:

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
* Phenotype: BMI, HDL and DBP

> **Recomendation**: We recommend selecting at least three phenotype variables to ensure a more comprehensive tutorial experience.

## Download the dataset:

Selecting the options indicated in the section before, go to the Download panel and select `Download SFTP script` in the directory `gwasphere/tutorial/vcf`, this is the file that contains the commands needed to retrieve the selected chromosome-level VCF files.

After, run the following commands that will create a directory called `vcf/` inside `tutorial/`, where all VCF will be downloaded and stored:

```bash
mkdir tutorial/vcf/
cd tutorial/vcf/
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

## Download the phenotype:

For each selected phenotype, navigate to the `Phenotypes` section and click on `Download phenotype` to download the corresponding phenotype file.
Save the downloaded file in the `tutorial/` directory.

At the end you should have three files:
* syn_rel1_chr.pheno2 (phenotype BMI)
* syn_rel1_chr.pheno3 (phenotype HDL cholesterol)
* syn_rel1_chr.pheno4 (phenotype Diastolic Blood Pressure (DBP))




