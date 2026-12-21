# scRNAseq-system-immunology-demo-2026101512

## Project overview
This project performs a basic single-cell RNA-seq analysis using Seurat.

It is designed for medical omics and system immunology practice, covering immune cell heterogeneity, quality control, clustering, and marker-gene visualization.

## Research field
- Medical omics
- System immunology
- Immune cell heterogeneity
- Single-cell transcriptomics

## Analysis workflow
1. Load 10X single-cell expression data and create a Seurat object.
2. Perform quality control.
3. Normalize the data and select highly variable genes.
4. Scale the data and run dimensionality reduction.
5. Cluster cells and generate UMAP plots.
6. Identify cluster marker genes and visualize key markers.

## Directory structure
```text
scRNAseq-system-immunology-demo-2026101512/
├─ README.md
├─ .gitignore
├─ scripts/
│  ├─ 01_create_seurat_object.R
│  └─ 02_qc_cluster_marker.R
├─ data/
│  ├─ raw/
│  └─ metadata/
├─ results/
│  ├─ objects/
│  └─ tables/
├─ figures/
│  └─ figure1/
└─ docs/
   └─ analysis_notes.md
```

## Input data
Place the 10X Genomics data in:

```text
data/raw/filtered_feature_bc_matrix/
```

This directory should contain:

- `barcodes.tsv.gz`
- `features.tsv.gz`
- `matrix.mtx.gz`

## Running order
Run the scripts from the project root in the following order:

```bash
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

## Output files
Main output files include:

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

## Notes
Large sequencing data and large Seurat objects are not uploaded to GitHub.