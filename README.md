# Computational Investigation of B-Raf Inhibitors Using SwissDock Molecular Docking

**Author:** Grace Amankwah Wilson  
**Institution:** North Carolina A&T State University  
**Course:** NANO 706 – Assignment 3  
**Date:** December 2026

## 1. Project Overview

Molecular docking is a computational technique used to predict the binding orientations and interactions of small molecules with target proteins.

This project employed SwissDock 2024 to reproduce a published molecular docking example involving dabrafenib and B-Raf kinase and independently investigate the binding of encorafenib under identical computational settings.

## 2. Research Objectives

- Reproduce the published dabrafenib–B-Raf molecular docking results.
- Independently investigate encorafenib using the same computational methodology.
- Compare the predicted binding poses and docking scores.
- Visualize the computational results using Python.

## 3. Computational Tools

- **SwissDock 2024:** Web-based molecular docking platform.
- **Attracting Cavities 2.0:** Physics-based molecular docking algorithm.
- **Protein Data Bank (PDB):** Source of the target protein structure.
- **Google Colab:** Browser-based Python programming environment.
- **Matplotlib:** Python library for data visualization.

## 4. Methodology and Docking Parameters

The ligand structures were provided using SMILES notation, while the target protein structure was retrieved from the Protein Data Bank using PDB ID 5HIE.

Chain A of B-Raf kinase was selected, after which SwissDock automatically prepared the ligand and selected protein chain for molecular docking.

The following computational parameters were maintained for both ligands:

| Parameter | Setting |
|---|---|
| Docking algorithm | Attracting Cavities 2.0 |
| Target protein | B-Raf kinase |
| PDB ID | 5HIE |
| Protein chain | A |
| Search box dimensions | 20 × 20 × 20 Å |
| Search box center | (-48, -3, 72) Å |
| Sampling exhaustivity | Low (180°) |
| Cavity prioritization | Buried (70) |
| Random initial conditions | 1 |

The top-ranked binding poses and their corresponding AC and SwissParam scores were selected for analysis.

## 5. Results and Discussion

| Docking investigation | AC score | SwissParam score |
|---|---:|---:|
| Dabrafenib (Published) | -130.9972 | -10.4698 |
| Dabrafenib (Reproduced) | -128.4651 | -10.4755 |
| Encorafenib (Independent) | -139.5738 | -10.5477 |

The reproduced dabrafenib results showed relative differences of approximately 1.93% and 0.054% in AC and SwissParam scores, respectively, compared with the published results.

The close numerical agreement supports the successful reproduction of the published computational example, although structural equivalence was not quantitatively established.

Encorafenib exhibited a slightly more negative SwissParam score than dabrafenib, suggesting comparable predicted binding favorability. However, the small difference does not establish superior experimental binding affinity.

The AC score was used to rank binding poses, while the SwissParam score was used to compare predicted binding favorability between ligands.

## 6. Data Visualization

The predicted binding poses were visualized using SwissDock. Python's Matplotlib library in Google Colab was employed to generate a comparative bar chart of the SwissParam scores.

The visualization compares:

- Published dabrafenib docking results.
- Reproduced dabrafenib docking results.
- Independently generated encorafenib docking results.

- ### Molecular Docking Results

#### Reproduced Dabrafenib Binding Pose

![Dabrafenib Binding Pose](Debrafenib_Low_Sampling.png)

#### Independently Generated Encorafenib Binding Pose

![Encorafenib Binding Pose](Encorafenib_Low_Sampling.png)

### Comparative Analysis

![SwissParam Score Comparison](SwissParam_Comparison.png)

### Central Figure

![SwissDock Central Figure](SwissDock_Central_Figure.png)

### Python Notebook

- [View Python Notebook](SwissDock.ipynb)
- [Run Notebook in Google Colab](https://colab.research.google.com/github/MissWilson981/Nano-706-Assignment-3/blob/main/SwissDock.ipynb)

### Original Computational Outputs

- [Dabrafenib Docking Results](Dabrafenib_BRAF_Low_Sampling.zip)
- [Encorafenib Docking Results](Encorafenib_BRAF_Low_Sampling.zip)
  

## 7. Scientific Impact

Web-based molecular docking supports structure-based drug discovery by predicting protein–ligand interactions and prioritizing compounds for experimental investigation.

This computational approach could potentially reduce research time, costs and material consumption.

## 8. Limitations and Future Directions

The study was limited to a single protein conformation, low sampling exhaustivity and single docking runs for the primary comparison.

The docking scores represent computational predictions rather than experimentally measured binding affinities.

Future investigations could incorporate:

- Higher sampling exhaustivity.
- Replicate docking calculations.
- Quantitative binding pose comparisons.
- Molecular dynamics simulations.
- Experimental binding assays.

## 9. Conclusion

SwissDock was successfully employed to reproduce comparable numerical results from a published molecular docking example and independently investigate encorafenib.

The study demonstrates the applicability of web-based molecular docking and Python-based data visualization in structure-based drug discovery.

## 10. Computational Resources

- [SwissDock](https://www.swissdock.ch/)
- [Protein Data Bank – 5HIE](https://www.rcsb.org/structure/5HIE)
- [Google Colab](https://colab.research.google.com/)
- [Matplotlib](https://matplotlib.org/)

## 11. Reference

Bugnon, M., Röhrig, U. F., Goullieux, M., Perez, M. A. S., Daina, A., Michielin, O., & Zoete, V. (2024). SwissDock 2024: Major enhancements for small-molecule docking with Attracting Cavities and AutoDock Vina. Nucleic Acids Research, 52, W324–W332.

https://doi.org/10.1093/nar/gkae300
