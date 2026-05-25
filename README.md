# Rabies in Ecuador: Spatiotemporal and Phylogenetic Analysis

[![DOI](https://img.shields.io/badge/DOI-10.1016/j.rvsc.2025.105912-blue)](https://doi.org/10.1016/j.rvsc.2025.105912)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

This repository contains the complete reproducible analysis pipeline for:

**Maldonado A, Espinoza J, Jarrin D, Jauregui D, Navarro JC, Ramírez JR, Acosta-España JD (2025).** *Spatial and phylogenetic insights into bovine rabies virus in Ecuador: Regional control implications.* Research in Veterinary Science, 196, 105912.

## Key findings

| Finding | Value |
|:--------|:------|
| TMRCA (Time to Most Recent Common Ancestor) | ~1749 |
| Substitution rate | 1.78 × 10⁻³ subs/site/year |
| Nucleotide diversity (π) | 0.031 |
| Tajima's D | -2.25 (p = 0.007) |
| Nearest phylogenetic neighbor | Peru (min distance = 0.0043) |
| Province with highest cases | Zamora Chinchipe (46.78%) |

## Repository structure
rabies-ecuador-spatiotemporal/
|-- data/ # Data files (see READMEs in subfolders)
|-- scripts/ # R and Python scripts for analysis
|-- results/ # Outputs: figures, trees, tables
|-- docs/ # Supplementary methods and parameters

## Requirements

**Software:**
- R ≥ 4.2 with packages: `ape`, `phytools`, `tidyverse`, `sf`, `spdep`, `ggplot2`, `ggtree`, `drc`
- Python 3.11 with: `matplotlib`, `networkx` (for haplotype network)
- IQ-TREE ≥ 2.0
- TempEst v1.5.3
- SaTScan™ 10.0 (optional)
- QGIS ≥ 3.28 (for final map styling)

## How to reproduce

### Phylogenetic analysis
```bash
iqtree2 -s data/processed/alignment/rabies_aligned.fasta -m TN+F+R2 -B 10000 -T AUTO
```

### Spatial analysis (KDE and Getis-Ord Gi*)
```r
source("scripts/04_kde_hotspots.R")
source("scripts/05_getis_ord.R")
```

### Citation

```bibtex
@article{maldonado2025spatial,
  title={Spatial and phylogenetic insights into bovine rabies virus in Ecuador: Regional control implications},
  author={Maldonado, Alexander and Espinoza, Jorge and Jarrin, David and Jauregui, Diego and Navarro, Juan-Carlos and Ramírez, José Rubén and Acosta-España, Jaime D},
  journal={Research in Veterinary Science},
  volume={196},
  pages={105912},
  year={2025},
  doi={10.1016/j.rvsc.2025.105912}
}
```

### License
This project is licensed under the MIT License - see the LICENSE file for details.
