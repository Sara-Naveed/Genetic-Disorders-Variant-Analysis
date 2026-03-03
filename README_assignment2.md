# Genetic Disorders Variant Analysis

## Overview
This repository contains the complete analysis of three genetic disorders using ClinVar, OMIM, UCSC Genome Browser, and ACMG/AMP classification guidelines.

## Author
Sara Naveed  
Assignment 2 - Advanced Computational Biology  
NUST SINES

## Selected Disorders

| Category | Disorder | Gene | Variant | Type |
|----------|----------|------|---------|------|
| Genetic Disorder | Sickle Cell Anemia | HBB | NM_000518.5(HBB):c.20A>T (p.Glu7Val) | Missense SNV |
| Genetic Disorder | Cystic Fibrosis | CFTR | NM_000492.4(CFTR):c.1521_1523delCTT (p.Phe508del) | Deletion |
| Rare Disease | Huntington's Disease | HTT | GRCh38/hg38 4p16.3-q12(chr4:85624-57073230)x3 | Copy Number Gain |

## Repository Contents

| File | Description |
|------|-------------|
| `Assignment_2_complete.xlsx` | Complete variant analysis with all fields |
| `variants.vcf` | VCF file with all 3 variants (GRCh38 coordinates) |
| `README.md` | This file |

## Methodology

### Step 1: Variant Selection from ClinVar
- Selected three well-characterized pathogenic variants from ClinVar
- Verified clinical significance and review status
- Ensured representation of different variant types

### Step 2: Variant Analysis
Each variant was analyzed for:
- Gene and protein change
- Variant type and consequence
- Clinical significance and conditions

### Step 3: Literature and Explanation
- Reviewed functional mechanism of each variant
- Documented how each variant causes disease at molecular level

### Step 4: OMIM Phenotype Analysis
- Accessed OMIM for each disorder
- Documented inheritance patterns, clinical features, and age of onset

### Step 5: UCSC Genome Browser
- Navigated to GRCh38/hg38 coordinates for each variant
- Checked AlphaMissense and RAVEL scores where applicable
- Note: AlphaMissense and RAVEL only apply to missense variants

### Step 6: ACMG/AMP Classification
Applied ACMG/AMP 2015 guidelines for each variant:
- **Sickle Cell Anemia**: PS3, PS4, PM5, PP1
- **Cystic Fibrosis**: PVS1, PS3, PS4, PM2, PP4
- **Huntington's Disease**: PS3, PS4, PM2, PP4

### Step 7: VCF File Creation
Created a properly formatted VCF file with GRCh38 coordinates including all three variants with clinical annotations.

## Variant Summary

### 1. Sickle Cell Anemia (HBB c.20A>T)
- **Chromosome**: chr11:5227002
- **Change**: Glutamic acid → Valine at codon 7
- **Mechanism**: HbS polymerizes under low oxygen, deforming RBCs into sickle shape
- **Classification**: Pathogenic
- **AlphaMissense**: 0.223 (likely_benign — underestimates due to polymerization mechanism)
- **REVEL**: ~0.525 (medium — underestimates pathogenicity)

### 2. Cystic Fibrosis (CFTR c.1521_1523delCTT)
- **Chromosome**: chr7:117548628
- **Change**: Deletion of phenylalanine at codon 508
- **Mechanism**: CFTR protein misfolds and is degraded before reaching cell surface
- **Classification**: Pathogenic
- **AlphaMissense**: 0.341 (likely_benign — not calibrated for deletion misfolding)
- **REVEL**: ~0.564 (medium — optimized for SNVs not deletions)

### 3. Huntington's Disease (HTT copy number gain)
- **Chromosome**: chr4:3074877
- **Change**: Copy number gain on 4p16.3-q12
- **Mechanism**: Expanded CAG repeat in HTT causes toxic protein aggregation
- **Classification**: Pathogenic
- **AlphaMissense**: Not applicable (missense variants only)
- **REVEL**: Not applicable (missense variants only)

## References
1. ClinVar database: https://www.ncbi.nlm.nih.gov/clinvar/
2. OMIM database: https://www.omim.org/
3. UCSC Genome Browser: https://genome.ucsc.edu/
4. Richards S, et al. (2015). Standards and guidelines for the interpretation of sequence variants. Genetics in Medicine.
5. GIAB CMRG benchmark: https://github.com/usnistgov/giab-cmrg-benchmarkset
