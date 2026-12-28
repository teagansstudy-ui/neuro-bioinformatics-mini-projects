# Neuro-Bioinformatics Mini-Projects

A collection of computational biology and bioinformatics notebooks exploring neural development, human brain organoid transcriptomics, and sequence analysis.

---

## 1. Transcriptional Maturation Trajectory in Human Cortical Organoids
**Notebook:** [`cortical_organoid_maturation_analysis.ipynb`](./cortical_organoid_maturation_analysis.ipynb)

### Overview
Human regionalized cortical organoids recapitulate key developmental milestones of human corticogenesis over long-term culture. This notebook models and visualizes normalized expression trajectories (`log2(TPM + 1)`) of canonical lineage markers across five differentiation stages (**Day 25 to Day 200**).

### Key Biological Transitions Modeled
- **Early Progenitor State (Day 25–50):** High expression of dorsal telencephalic neural progenitor markers (`PAX6`, `SOX2`).
- **Deep-to-Upper Layer Neurogenesis (Day 50–150):** Sequential emergence of deep-layer cortical neurons (`TBR1`, `BCL11B`) followed by upper-layer callosal projection neurons (`SATB2`) and glutamatergic markers (`SLC17A7`).
- **Late Astroglial Maturation (Day 150–200):** Upregulation of astrocyte markers (`GFAP`, `AQP4`) during prolonged organoid maturation.

### Output Visualizations

| Marker Expression Heatmap | Lineage Transition Trajectories |
| :---: | :---: |
| ![Organoid Marker Heatmap](./organoid_marker_heatmap.png) | ![Organoid Trajectory Lineplot](./organoid_trajectory_lineplot.png) |

### Tech Stack
- **Language:** Python 3
- **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`
- **Environment:** Jupyter Notebook / VS Code
