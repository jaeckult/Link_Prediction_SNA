# SECT-4321: Link Prediction in Social Networks

**Course:** Social Network Analysis (SECT-4321)  
**Track:** Track 2 — Recommendation Systems (Link Prediction)  
**Theme:** Predicting future connections using common-neighbor and matrix-based methods.

## Project Summary

This project implements **link prediction** on a network: we mask a fraction of edges, then use **Jaccard Coefficient** and **Adamic–Adar** algorithms to predict the missing links and evaluate accuracy.

## Requirements

- Python 3.8+
- Install: `pip install -r requirements.txt`

## Dataset

- **Default:** Zachary's Karate Club (built-in, 34 nodes, 78 edges) — reproducible and no download.
- **Optional:** Replace with co-authorship, friendship, or user–item interaction data by changing the data-loading cell.

## How to Run

1. Open `link_prediction_project.ipynb` in Jupyter.
2. Run all cells (Cell → Run All).
3. Results: visualizations, metric tables, and AUC/Precision@k scores.

## Deliverables Covered

| Requirement | Implementation |
|-------------|----------------|
| Snapshot of network | Load graph, basic stats, visualization |
| Mask % of edges (test set) | 15% of edges held out, rest for training |
| Jaccard & Adamic–Adar | Implemented from definition; scores for non-edges |
| Evaluate predictions | AUC-ROC, Precision@k, comparison table |

## Report Hints

- **Methodology:** Define Jaccard as \|Γ(u) ∩ Γ(v)\| / \|Γ(u) ∪ Γ(v)\| and Adamic–Adar as Σ_{z ∈ Γ(u)∩Γ(v)} 1 / log(degree(z)).
- **Results:** Use the notebook’s figures and tables (density, degree distribution, AUC, Precision@k).
- **Ethical impact:** Discuss bias in training data and fairness of link recommendations.
