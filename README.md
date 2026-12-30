# Breast Cancer Drug Discovery Pipeline (GSE67916)

A web-based bioinformatics workflow identifying hub genes and approved drug–target candidates from breast cancer gene expression data (**GSE67916**).

## Workflow Overview
1. **Differential Expression Analysis:** Identified significantly differentially expressed genes (DEGs) from NCBI GEO dataset **GSE67916** (`results/significant_DEGs_GSE67916.xlsx`).
2. **PPI Network Construction:** Built protein–protein interaction networks in **STRING** using *Homo sapiens* and high-confidence interaction score (**0.700**).
   - Downregulated network: **306 nodes**
   - Upregulated network: **1,096 nodes**
3. **Hub Gene Identification:** Calculated node degree in Google Sheets from STRING short `.tsv` edge lists and ranked the **Top 10 hub genes** for each network.
4. **Drug–Target Identification:** Queried Top 10 hub genes in **DGIdb** (v5.0.14), filtered for **Approved** drugs, and ranked candidates by DGIdb interaction score.

## Top 10 Hub Genes (by Degree)

### 306-Node Network (Downregulated)
| Rank | Gene | Degree |
| :---: | :--- | :---: |
| 1 | ESR1 | 17 |
| 2 | H4C6 | 16 |
| 3 | CALM3 | 11 |
| 4 | IGF1R | 10 |
| 5 | BCL2 | 10 |
| 6 | CCNB1 | 10 |
| 7 | ERBB4 | 9 |
| 8 | H3-3B | 9 |
| 9 | KIF14 | 9 |
| 10 | ITCH | 8 |

### 1,096-Node Network (Upregulated)
| Rank | Gene | Degree |
| :---: | :--- | :---: |
| 1 | TP53 | 95 |
| 2 | ANLN | 71 |
| 3 | ACTB | 68 |
| 4 | STAT1 | 61 |
| 5 | H4C6 | 52 |
| 6 | STAT3 | 44 |
| 7 | DDX58 | 44 |
| 8 | MAPK1 | 39 |
| 9 | IFIH1 | 38 |
| 10 | IFIT3 | 38 |

## Notable Approved Drug Candidates (DGIdb)
## Survival Analysis Validation (KM Plotter)
Kaplan–Meier survival analysis (`n = 4,929` breast cancer patients) validated the prognostic relevance of three top hub genes:

| Gene (Probe ID) | PPI Network | HR (95% CI) | Logrank P-value | High Expression Effect |
| :--- | :--- | :---: | :---: | :--- |
| ESR1 (`205225_at`) | Downregulated (306 nodes) | 0.64 (0.58–0.71) | `< 1e-16` | Better survival |
| BCL2 (`207005_s_at`) | Downregulated (306 nodes) | 0.73 (0.66–0.81) | `1.2e-9` | Better survival |
| TP53 (`201746_at`) | Upregulated (1,096 nodes) | 0.89 (0.80–0.98) | `0.023` | Modestly better survival |

### 306-Node Hub Genes (507 total interactions)
- **IGF1R:** Teprotumumab* (1.3378), Mecasermin* (0.6689 / 0.4778)
- **ESR1:** Lasofoxifene (0.6047), Camizestrant (0.5183), Elacestrant (0.4607), Estriol (0.3456), Estetrol (0.3456)
- **ERBB4:** Dacomitinib (0.2582 / 0.2439), Afatinib* (0.2439)

### 1,096-Node Hub Genes
- **ACTB:** Ethinyl Estradiol (1.3771), Cyclophosphamide (0.2573)
- **TP53:** Zanubrutinib (0.1653), Obinutuzumab (0.0992)
- **MAPK1:** Rebamipide (0.1479), Doxifluridine (0.0888)
- **STAT3:** Pyrimethamine (0.1395), Acitretin (0.1039)
- **STAT1:** Cisplatin (0.0782)

*\*Verify exact salt/variant suffix directly in the exported DGIdb CSV files.*

## Tools Used
- **NCBI GEO / GEO2R** (Dataset retrieval & DEGs)
- **STRING** (PPI network analysis, confidence ≥ 0.700)
- **Google Sheets** (Node degree calculation, filtering, ranking)
- **DGIdb** (Drug–gene interaction mining)

## Repository Contents
- `results/significant_DEGs_GSE67916.xlsx` — Significant DEGs
- `results/string_confidence_network_*.png` & `.tsv` — STRING PPI networks and edge lists
- `results/hub_genes_*.xlsx` — Degree-ranked hub genes
- `results/dgidb_306_nodes.csv` & `results/dgidb_1096_nodes.csv` — DGIdb drug–gene interaction tables
