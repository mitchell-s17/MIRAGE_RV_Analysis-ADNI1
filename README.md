#%% md
# ADNI Rare Variant Analysis Workflow

## Protocol Overview

This Jupyter notebook presents a complete computational protocol for conducting rare variant association studies in Alzheimer's Disease using data from the Alzheimer's Disease Neuroimaging Initiative cohort 1 (ADNI-1). The workflow implements the **MIRAGE** (**MI**xture model based **R**are variant **A**nalysis on **GE**nes) methodology to identify rare genetic variants associated with AD risk through systematic analysis of non-synonymous exonic variants.

## Study Specs

**Dataset**: Alzheimer's Disease Neuroimaging Initiative (ADNI-1) <br>
**Initial Sample**: 389 individuals (175 AD cases, 214 cognitively normal controls) <br>
**Final Analysis**: 308 individuals (137 AD cases, 171 controls) following quality control <br>
**Variant Classification**: Rare variants (MAF 0.005–0.01) <br>
**Target Variants**: Non-synonymous exonic variants (stopgain, stoploss, nonsynonymous SNVs) <br>
**Statistical Method**: Gene-based rare variant burden testing with MIRAGE <br>

## Framework

This protocol follows established practices for rare variant association studies, incorporating: <br>
- Comprehensive quality control procedures for genotype and phenotype data <br>
- Genome coordinate conversion (hg18 → hg19) and reference panel harmonisation <br>
- Statistical imputation using the Haplotype Reference Consortium (HRC) panel <br>
- Functional variant annotation with multiple prediction algorithms <br>
- Gene-level association testing accounting for variant functional categories <br>

## Pipeline Structure

The workflow comprises seven sequential 'modules':

1. **Data Preparation** — Sample filtering, phenotype curation <br>
2. **Liftover** — Genome coordinate standardisation <br>
3. **Phasing** — Haplotype inference using ShapeIT2 for imputation preparation <br>
4. **Imputation** — Genome-wide variant imputation via Michigan Imputation Server <br>
5. **Post-Imputation QC** — Quality metric filtering and rare variant selection <br>
6. **Annotation** — Functional consequence prediction and variant prioritisation <br>
7. **MIRAGE Analysis** — Gene-based rare variant association testing <br>

## Use
Each script is designed for ease of use and customisation. Each script clearly marks user-editable sections as "USER-DEFINED INPUTS (EDIT HERE)" where users can specify file paths for the required input files. The "DO NOT EDIT BELOW THIS LINE" sections contain core processing code, which can typically remain unchanged for standard analyses but may need updated to add add extra covariates/confounders (e.g., additional demographic variables). This structure makes it simple to tailor the workflow to a different dataset or research question with minimal updates required.

## Citation

This protocol is based on the methodology described in: <p>

> Xiong, W., Cai, J., Li, R., Wen, C., & Tan, H. (2022). Rare Variant Analysis and Molecular Dynamics Simulation in Alzheimer's Disease Identifies Exonic Variants in FLG. *Genes*, 13(5), 838. https://doi.org/10.3390/genes13050838

**Protocol Version**: 1.0 <br>
**Last Updated**: August 2025
