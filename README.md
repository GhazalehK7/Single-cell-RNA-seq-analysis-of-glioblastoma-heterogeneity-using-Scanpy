# Single-cell RNA-seq analysis of glioblastoma heterogeneity using Scanpy

## Overview

This project analyzes a public single-cell RNA-seq dataset of primary human glioblastoma (GBM) using Python and Scanpy. The goal is to build a reproducible single-cell workflow and investigate transcriptional heterogeneity across GBM tumor cells, with emphasis on proliferation, angiogenesis/stress, EGFR-associated signaling, and resistance-associated marker expression.

The analysis uses the Patel et al. GBM single-cell RNA-seq dataset from GEO accession GSE57872.

## Biological question

Glioblastoma is highly heterogeneous. This project asks whether GBM single cells separate by patient identity, whether Leiden clustering identifies transcriptionally distinct programs, and whether clusters are enriched for markers such as TOP2A, VEGFA, and EGFR.

## Dataset

- Dataset: GSE57872
- Disease: Glioblastoma
- Samples used: primary GBM single cells from MGH26, MGH28, MGH29, MGH30, and MGH31
- Final analyzed object: 365 primary GBM cells × 5,948 genes

## Important preprocessing note

The downloaded GEO matrix was already processed and contained negative expression values. Therefore, standard raw-count quality control, total-count normalization, and log transformation were not applied.

Instead, the workflow used filtering to primary GBM cells, expression inspection, zero-variance gene removal, highly variable gene selection, PCA, neighborhood graph construction, UMAP, Leiden clustering, marker discovery, and manual biological annotation.

## Workflow

### 1. Data loading

The processed GBM expression matrix was downloaded from GEO and loaded into an AnnData object. Samples were filtered to retain primary GBM single cells from five tumors.

### 2. Quality control

Conventional count-based QC metrics were inspected but not used for filtering because the matrix was already transformed and included negative values. All 365 primary GBM cells were retained.

### 3. Dimensionality reduction

Highly variable genes were selected, followed by PCA and UMAP. The UMAP showed strong patient-associated structure, indicating that intertumoral heterogeneity was the dominant source of variation.

![UMAP by patient](figures_final/umap_01_patient.png)

### 4. Leiden clustering and annotation

Leiden clustering identified six transcriptional programs. Most clusters were dominated by a single patient, showing strong intertumoral heterogeneity.

![Annotated programs](figures_final/umap_02_annotated_programs.png)

| Cluster | Annotation | Main biological signal |
|---|---|---|
| 0 | ECM/stress-like MGH28 | TIMP1, CTSB, FABP5 |
| 1 | Proliferative EGFR-high | TOP2A, FIGNL1, UHRF1, TLK1, EGFR |
| 2 | Reactive/mesenchymal-like MGH29 | CD44, CHI3L2, SERPINA3, GFAP |
| 3 | Angiogenic EGFR-high | VEGFA, EGFR, TMEM45A |
| 4 | EGFR-high biosynthetic MGH26 | EGFR, BCAN, SEC61G |
| 5 | Small myelin-like/glial-like | PTGDS, KLK6, CLDN11, PLP1, MBP |

## Target marker visualization

The available target markers were TOP2A, VEGFA, and EGFR.

![Target gene UMAPs](figures_final/umap_03_target_gene_umaps.png)

Main observations:

- TOP2A was highest in the proliferative EGFR-high cluster.
- VEGFA was highest in the angiogenic EGFR-high cluster.
- EGFR was enriched in multiple tumor programs, including proliferative, angiogenic, and MGH26-associated biosynthetic clusters.

## Curated GBM marker panel

A curated marker panel supported the biological annotations.

![Curated marker dotplot](figures_final/05_curated_marker_dotplot.png)

Marker groups:

- Proliferation: TOP2A, FIGNL1, UHRF1, TLK1
- Angiogenesis/stress: VEGFA, TIMP1, CTSB, TMEM45A
- EGFR/classical-like: EGFR, BCAN, SEC61G
- Reactive/mesenchymal-like: CD44, CHI3L2, SERPINA3, GFAP
- Myelin/glial-like: PTGDS, KLK6, CLDN11, PLP1, MBP

## Key results

Patient identity was the dominant source of transcriptional variation in this processed GBM single-cell dataset. Despite this patient-level structure, marker analysis identified biologically interpretable programs, including a TOP2A-high proliferative/EGFR-high program, a VEGFA-high angiogenic/EGFR-high program, a CD44/CHI3L2/SERPINA3 reactive or mesenchymal-like program, an EGFR-high biosynthetic program, and a small myelin-like/glial-like subgroup.

## Limitations

Several planned GBM markers, including MKI67, MGMT, SOX2, and OLIG2, were absent from the processed GEO matrix. Therefore, therapy-resistance interpretation was limited to available genes such as EGFR, VEGFA, and TOP2A.

This project is not a treatment-response analysis because the dataset does not contain paired sensitive versus resistant tumor samples. Instead, it investigates transcriptional heterogeneity and resistance-associated marker expression in primary GBM single cells.

## Skills demonstrated

- single-cell RNA-seq analysis with Scanpy
- AnnData object handling
- highly variable gene selection
- PCA and UMAP
- Leiden clustering
- marker gene discovery
- cancer biology interpretation
- publication-style figure generation
- reproducible GitHub project organization
