# ALS–CHIT1 Multi-Omics Analysis

This repository contains Python workflows for analyzing CHIT1-associated gene expression in publicly available ALS (Amyotrophic Lateral Sclerosis) transcriptomic datasets.

The scripts perform GEO data inspection, differential gene expression analysis, CHIT1 expression assessment, co-expression analysis, and negative-binomial generalized linear modelling. Generated DEG tables and summary JSON files are stored in `data/` and in the repository root.

## Data Sources

- **GSE153960:** post-mortem ALS spinal cord RNA-seq from the NYGC ALS Consortium
- **GSE124439:** post-mortem ALS frontal and motor cortex RNA-seq
- **GSE112676:** whole-blood microarray data

All three datasets are publicly available through NCBI GEO.

## Repository Contents

- `run_multiomics_analysis.py` - limma-style empirical-Bayes analysis, co-expression analysis, CHIT1 comparison, and compound efficacy sensitivity checks
- `run_deseq2_nb_glm.py` - DESeq2 median-of-ratios normalization and negative-binomial GLM with empirical-Bayes dispersion shrinkage
- `inspect_geo_schemas.py` - inspection of GEO series-matrix metadata, count matrices, and platform annotations
- `data/` - generated full differential-expression tables
- `multiomics_audit_summary.json` - CHIT1 and cross-dataset analysis summary
- `deseq2_nb_summary.json` - DESeq2 negative-binomial CHIT1 and DEG summary

## Requirements

The analysis scripts use Python 3 with:

- NumPy
- pandas
- SciPy
- PyTorch

Install the dependencies with:

```bash
pip install numpy pandas scipy torch
```

## Raw Data

The scripts expect a local GEO download directory containing the series-matrix files, count or raw CEL data, GPL annotations, and HGNC gene-symbol mapping used by the workflows. Both analysis scripts currently define this directory as `/home/info/als_chit1_remediation/raw_geo`; update `RAW_DIR` in the script you run if your files are stored elsewhere.

The repository does not include the raw GEO downloads. The scripts write their results to the directory defined by `RES_DIR`, which is currently `/home/info/als_chit1_remediation/results`. Update `RES_DIR` to write outside that fixed location.

## Running the Analysis

Inspect the downloaded GEO file schemas:

```bash
python inspect_geo_schemas.py
```

Run the multi-omics and co-expression workflow:

```bash
python run_multiomics_analysis.py
```

Run the negative-binomial DESeq2-style workflow:

```bash
python run_deseq2_nb_glm.py
```

The scripts may download or process several gigabytes of GEO data and are not lightweight smoke tests. GPU code is currently configured to run on CPU in `run_deseq2_nb_glm.py`.
