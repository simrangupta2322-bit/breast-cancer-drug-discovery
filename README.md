# breast-cancer-drug-discovery
In-silico identification of breast cancer drug-resistance genes, pathways, and candidate drug targets using NCBI GEO, STRING, DGIdb, and KM Plotter.
# Breast Cancer Drug Resistance & Target Discovery

**Status:** In Progress (Day 1 Complete — Dataset Locked)

## Project Goal
This in-silico bioinformatics project investigates the molecular mechanisms of **tamoxifen resistance** in ER-positive (ER+) breast cancer. By comparing gene expression profiles of tamoxifen-resistant and tamoxifen-sensitive breast cancer cells, this workflow aims to:
1. Identify significantly upregulated and downregulated genes driving drug resistance.
2. Determine the key biological pathways and protein–protein interaction (PPI) hub genes involved.
3. Evaluate clinical survival relevance and prioritize druggable targets for potential drug repurposing.

*Note: This is a computational hypothesis-generation study intended to guide future experimental validation.*

## Dataset Source
* **GEO Accession:** `GSE67916`
* **Title:** Gene expression analysis in tamoxifen resistant ER+ breast cancer cell lines
* **Organism:** *Homo sapiens*
* **Experiment Type:** Expression profiling by array
* **Platform:** `GPL570` (`[HG-U133_Plus_2] Affymetrix Human Genome U133 Plus 2.0 Array`)
* **BioProject:** `PRJNA281201`
* **Total Samples:** 18 (4 tamoxifen-resistant `TamR` cell lines vs. parental tamoxifen-sensitive `MCF7/S0.5`)

## Workflow & Tools
1. **Data Selection:** NCBI GEO (`GSE67916`)
2. **Differential Expression Analysis:** GEO2R
3. **Pathway Enrichment (GO / KEGG):** Enrichr / DAVID / ShinyGO
4. **Protein–Protein Interaction (PPI) Network:** STRING
5. **Drug–Gene Target Discovery:** DGIdb & DrugBank
6. **Clinical Survival Validation:** Kaplan–Meier Plotter

## Repository Structure
* `data/` — Dataset notes and sample group definitions
* `results/` — Exported DEG tables, volcano plots, pathway charts, PPI networks, and survival curves
* `LICENSE` — MIT License
* `README.md` — Project overview, methods, and findings

## Results
*To be updated as analysis progresses (Days 2–14).*
