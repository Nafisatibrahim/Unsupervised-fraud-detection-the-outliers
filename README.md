# Beyond Labels: Unsupervised Anomaly Detection for Financial Fraud

![Beyond Labels: Unsupervised Fraud Detection animated banner](assets/fraud_detection_banner.gif)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit--learn](https://img.shields.io/badge/scikit--learn-anomaly%20detection-F7931E?logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-autoencoders-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Kaggle](https://img.shields.io/badge/Data-Kaggle-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/)

This repository contains the research code and materials for the [Women in Mathematics Directed Research Program (WiM DRP)](https://uwaterloo.ca/women-in-mathematics/directed-reading-research-programs-drp) at the University of Waterloo, Fall 2026. The project team is **The Outliers**.

### Project site

| | |
|---|---|
| **[Project page](https://nafisatibrahim.github.io/unsupervised-fraud-detection-the-outliers/)** | Overview, dataset, methods and results |
| **[Slides](https://nafisatibrahim.github.io/unsupervised-fraud-detection-the-outliers/slides.html)** | The deck as presented, viewable and downloadable |
| **[Team](https://nafisatibrahim.github.io/unsupervised-fraud-detection-the-outliers/team.html)** | Who built it |


## Project Overview

Financial fraud is difficult to identify because fraudulent transactions are rare, evolving, and often poorly represented by reliable labels. This project investigates whether unsupervised anomaly detection can identify potentially fraudulent transactions without using fraud labels during model training.

We compare two primary methods, Isolation Forest and Local Outlier Factor (LOF), on the IEEE-CIS Fraud Detection dataset. Autoencoders are included as a stretch goal. Labels are withheld during training and are used only after scoring for evaluation and analysis.

## Research Questions

1. **RQ1:** How effectively can Isolation Forest and Local Outlier Factor identify fraudulent transactions in the IEEE-CIS Fraud Detection dataset without using fraud labels during training?
2. **RQ2:** How does detection quality (precision-recall AUC, ROC AUC, and precision at a fixed review budget) compare between the two methods?
3. **RQ3:** How do computational cost and sensitivity to the contamination assumption compare between the two methods?

## Dataset

The project uses the **IEEE-CIS Fraud Detection** dataset from Kaggle: identity and transaction features from an e-commerce fraud detection competition.

Download instructions, the expected Kaggle identifier, and data-handling notes are in [data/README.md](data/README.md). Raw data is not committed to this repository. During training, remove or withhold the target label and any direct leakage features; restore the labels only for post-hoc evaluation.

## Methods

### Isolation Forest

![Isolation Forest](https://img.shields.io/badge/Method-Isolation%20Forest-2E7D32)

Isolation Forest isolates observations by randomly partitioning the feature space. Rare and unusual observations tend to be isolated in fewer splits, producing higher anomaly scores.

### Local Outlier Factor

![Local Outlier Factor](https://img.shields.io/badge/Method-Local%20Outlier%20Factor-7E57C2)

LOF compares the local density around an observation with the density around its neighbors. An observation in a substantially less-dense region than its neighbors is treated as a local outlier.

### Autoencoders (stretch goal)

![Autoencoders](https://img.shields.io/badge/Method-Autoencoders-FB8C00)

An autoencoder is a neural network trained to reconstruct predominantly normal transaction data. A large reconstruction error can indicate an anomalous transaction. This method will be implemented if time and compute resources permit.

## Results

The final presentation was delivered on **December 4, 2026**. Evaluated on all 590,540 transactions, of which 20,663 (3.50%) are labelled fraud. Both methods are compared at the same review budget: the top 3.5% of scored transactions, which is 20,668 rows and matches the base rate.

| Metric | Isolation Forest | LOF | Random |
|---|---|---|---|
| ROC-AUC | **0.7568** | 0.7134 | 0.5000 |
| PR-AUC | **0.1379** | 0.0910 | 0.0350 |
| Precision @ 3.5% | **23.38%** | 14.56% | 3.50% |
| Recall @ 3.5% | **23.39%** | 14.57% | 3.50% |
| Runtime, full dataset | **11.8 s** | 509.2 s | - |
| Cost per transaction scored | **20 us** | 862 us | - |

Final configurations: Isolation Forest with 100 trees, `max_samples=512`, `contamination=0.05`. LOF with `n_neighbors=160` fitted on a 50,000-row reference set and used to score the full dataset.

**RQ1.** Both methods detect fraud without labels, and neither does it well. Isolation Forest reaches a PR-AUC of 0.1379 against a random baseline of 0.0350, a lift of 3.94x. LOF reaches 0.0910, a lift of 2.60x. Both rank fraud above chance, and both leave roughly three in four flagged transactions as false positives.

**RQ2.** Isolation Forest is ahead on every detection metric, but the two methods disagree far more than those numbers suggest:

| Fraud caught | Count | Share of all fraud |
|---|---|---|
| Both methods | 1,938 | 9.4% |
| Isolation Forest only | 2,895 | 14.0% |
| LOF only | 1,072 | 5.2% |
| Missed by both | 14,758 | 71.4% |

Of the 5,905 frauds caught at all, 3,967 (67%) are found by exactly one of the two methods. That disagreement is the strongest argument in these results for combining them.

**RQ3.** Isolation Forest runs 43x faster and scales far better. It builds each tree from a fixed-size subsample, so cost grows about 1.2x each time the data doubles. LOF compares every point with its neighbours, and cost grows about 4.2x per doubling: 8.2 s at 25k rows, 29.8 s at 50k, 119.6 s at 100k, 636.2 s at 200k. Contamination moves the decision threshold rather than the ranking, so it changes review volume without changing ROC-AUC or PR-AUC.

**Why performance is bounded here.** A UMAP projection of the feature space shows most fraud sitting *inside* the dense clusters of legitimate traffic rather than away from them. Isolation Forest flags tight compact groups, LOF flags scattered points, and the fraud both methods miss is not geometrically unusual at all. The 71.4% missed is a property of the data as much as of the methods.

The full deck is on the project site: **[view the slides](https://nafisatibrahim.github.io/unsupervised-fraud-detection-the-outliers/slides.html)**.

## Repository Structure

```text
.
├── README.md
├── index.html                # project page (GitHub Pages)
├── slides.html               # the deck, embedded and downloadable
├── team.html                 # the team
├── requirements.txt
├── data/
│   └── README.md             # how to obtain the dataset; raw data is not committed
├── notebooks/                # the shared pipeline, run in order
│   ├── 01-data-preparation.ipynb
│   ├── 02_eda.ipynb
│   ├── 03-isolation-forest.ipynb
│   ├── 04-lof.ipynb
│   └── 05-evaluation.ipynb
├── 01_brooke/                # per-mentee working notebooks
├── 02_joyce/
├── 03_milly/
├── 04_olivia/
├── presentation/
│   └── beyond-labels-slides.pdf   # the deck as presented
├── tasks/                    # the eight weekly task briefs
├── results/                  # generated figures, metrics and tables
└── paper/                    # drafts, references, final materials
```

The `notebooks/` directory holds the shared pipeline that produces the reported numbers. Each mentee folder holds that person's own experiments. Generated outputs under `results/` are not committed; re-running the notebooks recreates them.

## Setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/Nafisatibrahim/unsupervised-fraud-detection-the-outliers
cd unsupervised-fraud-detection-the-outliers
python -m venv .venv
```

Activate the environment:

```bash
# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Configure Kaggle credentials according to the Kaggle documentation before downloading data. Then follow [data/README.md](data/README.md). Kaggle credentials must never be committed.

## Running the Code

Start Jupyter from the repository root:

```bash
jupyter lab
```

Run notebooks in this order for each method:

1. Load and inspect the IEEE-CIS Fraud Detection dataset.
2. Separate labels and exclude leakage-prone columns.
3. Fit preprocessing transformations on the training features only.
4. Train the anomaly detector without labels.
5. Save scores and predictions under the matching `results/` directory.
6. Evaluate against the withheld labels using metrics such as precision-recall AUC, ROC AUC, precision at a fixed review budget, recall, and the confusion matrix.

Keep experiments and outputs clearly named, and compare methods against each other using consistent metrics.

## Reproducibility Notes

- Record random seeds, feature-selection decisions, preprocessing steps, model parameters, and contamination or threshold choices.
- Do not tune models against labels during the unsupervised training phase.
- Treat labels as an evaluation artifact and document every post-hoc thresholding rule.
- Save environment and experiment details with result files where practical.

## Team

**The Outliers**, mentee team for the [Women in Mathematics Directed Research Program](https://uwaterloo.ca/women-in-mathematics/directed-reading-research-programs-drp) at the University of Waterloo, Fall 2026.

| | Degree | | |
|---|---|---|---|
| **Olivia Comisso** | Mathematics & Business Administration, Double Degree | [LinkedIn](https://www.linkedin.com/in/olivia-comisso) | [GitHub](https://github.com/oliviacomisso-a11y) |
| **Brooke Crichlow** | Mathematics & Business Administration, Double Degree | [LinkedIn](https://www.linkedin.com/in/brooke-crichlow/) | [GitHub](https://github.com/hibc24) |
| **Joyce Mai** | Applied Science in Computer Engineering | [LinkedIn](https://www.linkedin.com/in/joyce-mai-tt9898/) | [GitHub](https://github.com/JoyceMaidd) |
| **Milly Chai** | Mathematics & Business Administration, Double Degree | [LinkedIn](https://www.linkedin.com/in/milly-chai) | [GitHub](https://github.com/millxcc7) |
| **Nafisat Ibrahim** *(mentor)* | Master of Mathematics in Data Science | [LinkedIn](https://www.linkedin.com/in/nafisatibrahim/) | [GitHub](https://github.com/Nafisatibrahim) |

More on the [team page](https://nafisatibrahim.github.io/unsupervised-fraud-detection-the-outliers/team.html).

## License

See [LICENSE](LICENSE) for the repository license. Dataset licenses and terms are determined by the respective Kaggle dataset owners and must be reviewed before redistribution.
