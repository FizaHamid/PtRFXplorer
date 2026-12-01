<!-- ====================================================================
  DRAFT NOTE: Items marked  <!-- TODO -->  or written as <PLACEHOLDER> must be
  checked against the real code (script names, flags, model types, metrics).
  Delete this block before committing.
===================================================================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=PtRFXplorer&fontSize=64&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=tRNA-derived%20fragment%20prediction%2C%20sub-classification%20%26%20target%20discovery&descAlignY=60&descSize=17" alt="PtRFXplorer banner"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.9%2B-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/ML-deep%20learning-orange" alt="ML"/>
  <img src="https://img.shields.io/badge/domain-tRF%20biology-8A2BE2" alt="Domain"/>
  <img src="https://img.shields.io/badge/models-BindOrLie%20%7C%20PredOFrags-success" alt="Models"/>
  <img src="https://img.shields.io/badge/license-MIT-lightgrey" alt="License"/> <!-- TODO: confirm license -->
  <img src="https://img.shields.io/badge/status-active-brightgreen" alt="Status"/>
</p>

<p align="center">
  <b>A unified toolkit for studying tRNA-derived fragments (tRFs):</b><br/>
  <i>PredOFrags</i> finds and classifies them, <i>BindOrLie</i> predicts what they target.
</p>

---

## Table of Contents

- [Overview](#overview)
- [The Two Models](#the-two-models)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Usage](#usage)
  - [PredOFrags](#predofrags-usage)
  - [BindOrLie](#bindorlie-usage)
  - [End-to-end example](#end-to-end-example)
- [Workflows](#workflows)
- [Input and Output Formats](#input-and-output-formats)
- [Performance](#performance)
- [Citation](#citation)
- [Authors and Contributions](#authors-and-contributions)
- [License](#license)
- [Contact](#contact)

---

## Overview

tRNA-derived fragments (tRFs) are small non-coding RNAs cleaved from mature or precursor tRNAs. They regulate gene expression, often in a miRNA-like manner, yet they are poorly annotated compared with miRNAs. **PtRFXplorer** bundles two complementary machine-learning models that cover the two main computational bottlenecks:

| Question | Model | Task |
|---|---|---|
| *Which small RNAs are tRFs, and what type are they?* | **PredOFrags** | tRF prediction and sub-classification |
| *Which transcripts does a tRF bind?* | **BindOrLie** | tRF target prediction (bind vs. non-bind) |

The two models can be used independently or chained: PredOFrags output feeds directly into BindOrLie.

---

## The Two Models

### PredOFrags
*Developed by Ananya.*

- Predicts whether an input small RNA sequence is a tRF.
- Sub-classifies predicted tRFs into types such as **5'-tRF, 3'-tRF, i-tRF, 5'-tiRNA (tRH), 3'-tiRNA** (<!-- TODO: confirm exact classes used -->).
- Input: RNA/DNA sequences (FASTA). Output: per-sequence label, class and confidence score.

### BindOrLie
*Developed by Fiza.*

- Predicts whether a given tRF binds a candidate target transcript region.
- Input: tRF sequence and target (mRNA/UTR/CDS) sequence pairs. Output: binding probability and a binary call (**Bind** / **Lie**, i.e. non-binding).
- Model: XGBoost classifier on **65 quantitative and categorical features** spanning six biological categories per tRF-mRNA pair, focused on **plant tRFs** with degradome-validated targets.
- <!-- TODO: name the six feature categories and the training data source -->

---

## Repository Structure

```text
PtRFXplorer/
├── BindOrLie/                  # BindOrLie model folder (contents: see TODO below)
├── PredOFrags/                 # PredOFrags model folder (contents: see TODO below)
├── data/                       # training / benchmark data
├── docs/                       # GitHub Pages documentation
│   ├── _config.yml             # Jekyll configuration
│   └── index.md                # documentation homepage
├── example_data/               # small demo inputs
├── model/
│   ├── best_xgboost_trf_target_model.pkl   # pre-trained XGBoost target model
│   ├── best_model_features.txt             # selected feature list
│   ├── pr_curves_data.csv                  # precision-recall evaluation data
│   └── roc_curves_data.csv                 # ROC evaluation data
├── scripts/
│   └── model_selector.py       # multi-model benchmarking and selection
├── feature_extraction.py       # Step 1: 65-feature extraction for tRF-mRNA pairs
├── model.py                    # Step 2: target prediction with trained XGBoost model
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

> **TODO:** top-level layout above matches the repository. Contents of `BindOrLie/`, `PredOFrags/`, `data/`, `example_data/` and any extra files in `scripts/` were not visible; list them with `tree -L 2 BindOrLie PredOFrags data example_data scripts`. Confirm whether `best_model_features.txt` and the curve CSVs sit directly in `model/` or in a subfolder.

---

## Installation

```bash
# 1. Clone
git clone https://github.com/FizaHamid/PtRFXplorer.git
cd PtRFXplorer

# 2. Create environment
conda create -n ptrfxplorer python=3.9 -y
conda activate ptrfxplorer

# 3. Install dependencies
pip install -r requirements.txt
```

**Requirements:** Python 3.9+, plus the packages listed in `requirements.txt` (<!-- TODO: confirm; BindOrLie uses XGBoost -->). A GPU is optional but recommended for training.

### HPC / SLURM (optional)

```bash
#!/bin/bash
#SBATCH --job-name=ptrfxplorer
#SBATCH --cpus-per-task=8
#SBATCH --mem=32G
#SBATCH --time=04:00:00
#SBATCH --output=logs/%x_%j.out

source ~/.bashrc
conda activate ptrfxplorer
cd /path/to/PtRFXplorer

python PredOFrags/scripts/predict.py --input example_data/test.fa --output PredOFrags/results/
```

---

## Usage

> Script names and flags below are **placeholders**; align them with each script's `--help`.

### PredOFrags Usage

**Predict and sub-classify tRFs**

```bash
python PredOFrags/scripts/predict.py \
    --input  example_data/small_rna.fa \
    --model  PredOFrags/models/best_model.pt \
    --output PredOFrags/results/predictions.tsv
```

**Train**

```bash
python PredOFrags/scripts/train.py \
    --train data/processed/predofrags_train.csv \
    --val   data/processed/predofrags_val.csv \
    --epochs 50 --batch-size 64 \
    --out-dir PredOFrags/models/
```

| Argument | Description |
|---|---|
| `--input` | FASTA file of small RNA sequences |
| `--model` | Path to trained model |
| `--output` | Output TSV path |

### BindOrLie Usage

BindOrLie is a two-step workflow. **Inputs:** `pairs.tsv` (query tRF-target pair list), `trfs.fasta` (tRF sequences), `transcripts.fasta` (reference target transcript / CDS sequences).

```bash
# Step 1: extract the 65 features for every candidate tRF-mRNA pair -> feature.tsv
python feature_extraction.py \
    --pairs pairs.tsv --trf trfs.fasta --transcripts transcripts.fasta \
    --output feature.tsv

# Step 2: predict targets with the pre-trained XGBoost model
python model.py \
    --features feature.tsv \
    --model model/best_xgboost_trf_target_model.pkl \
    --output binding_predictions.tsv
```

> **TODO:** the flag names above are placeholders; replace them with the real ones from `python feature_extraction.py --help` and `python model.py --help`.

**Benchmark / retrain model choice**

```bash
python scripts/model_selector.py   # TODO: add arguments
```

### End-to-end example

```bash
# Step 1: identify and classify tRFs
python PredOFrags/scripts/predict.py -i smallrna.fa -o PredOFrags/results/preds.tsv

# Step 2: keep predicted tRFs and convert to FASTA
awk -F'\t' '$2=="tRF"{print ">"$1"\n"$3}' PredOFrags/results/preds.tsv > trfs.fa   # TODO: adjust columns

# Step 3: predict their targets (flags are placeholders)
python feature_extraction.py --pairs pairs.tsv --trf trfs.fa --transcripts transcripts.fa --output feature.tsv
python model.py --features feature.tsv --model model/best_xgboost_trf_target_model.pkl --output targets.tsv
```

---

## Workflows

### PredOFrags: tRF prediction and sub-classification

```mermaid
flowchart TD
    A[Small RNA sequences<br/>FASTA] --> B[Preprocessing<br/>length filter, RNA to DNA, dedup]
    B --> C[Feature extraction<br/>k-mers / encodings / structure]
    C --> D{Stage 1<br/>Is it a tRF?}
    D -- No --> E[Non-tRF]
    D -- Yes --> F{Stage 2<br/>Sub-classification}
    F --> G[5'-tRF]
    F --> H[3'-tRF]
    F --> I[i-tRF]
    F --> J[5'/3'-tiRNA]
    G & H & I & J --> K[Output table<br/>label, class, confidence]
```

### BindOrLie: tRF target prediction

```mermaid
flowchart TD
    A[trfs.fasta<br/>tRF sequences] --> D
    B[transcripts.fasta<br/>target transcripts / CDS] --> D
    C[pairs.tsv<br/>query tRF-target pairs] --> D
    D[feature_extraction.py<br/>65 features, 6 categories] --> E[feature.tsv<br/>65-column feature matrix]
    E --> F[model.py<br/>XGBoost inference<br/>model/best_xgboost_trf_target_model.pkl]
    F --> G{Binding probability}
    G -- ">= threshold" --> H[Bind]
    G -- "< threshold" --> I[Lie / non-binding]
    H --> J[Predicted target table]
    I --> J
```

### Combined pipeline

```mermaid
flowchart LR
    A[Small RNA-seq /<br/>sequences] --> B[PredOFrags]
    B --> C[Classified tRFs]
    C --> D[BindOrLie]
    E[Transcriptome] --> D
    D --> F[Predicted tRF-target<br/>interactions]
    F --> G[Downstream:<br/>GO / pathway analysis,<br/>experimental validation]
```

> Diagrams are written as the generic workflow of each task. **TODO:** adjust boxes to the actual preprocessing, features and architecture used in the code.

---

## Input and Output Formats

**PredOFrags output (TSV)**

| sequence_id | prediction | tRF_class | confidence |
|---|---|---|---|
| seq_001 | tRF | 5'-tRF | 0.97 |
| seq_002 | non-tRF | - | 0.91 |

**BindOrLie output (TSV)**

| tRF_id | target_id | binding_probability | call |
|---|---|---|---|
| trf_001 | gene_A | 0.93 | Bind |
| trf_001 | gene_B | 0.12 | Lie |

---

## Performance

<!-- TODO: fill with real numbers from your evaluation. Do not leave placeholders in the published version. -->

| Model | Dataset | Accuracy | Precision | Recall | F1 | AUROC |
|---|---|---|---|---|---|---|
| PredOFrags (tRF vs. non-tRF) | `<test set>` | - | - | - | - | - |
| PredOFrags (sub-class) | `<test set>` | - | - | - | - | - |
| BindOrLie | `<test set>` | - | - | - | - | - |

---

## Citation

If you use PtRFXplorer, please cite:

```bibtex
@software{ptrfxplorer,
  title  = {PtRFXplorer: tRF prediction, sub-classification and target prediction},
  author = {Hamid, Fiza and <Ananya surname>},
  year   = {2026},
  url    = {https://github.com/FizaHamid/PtRFXplorer}
}
```

---

## Authors and Contributions

| Author | Contribution |
|---|---|
| **Fiza** | BindOrLie, tRF target prediction model |
| **Ananya** | PredOFrags, tRF prediction and sub-classification model |

Contributions are welcome: fork the repository, create a feature branch, and open a pull request. Please open an issue first for major changes.

---

## License

Distributed under the **MIT License** (<!-- TODO: confirm -->). See `LICENSE` for details.

---

## Contact

- Fiza Hamid: <!-- email / GitHub: [@FizaHamid](https://github.com/FizaHamid) -->
- Ananya: <!-- email / GitHub -->
- Issues: <https://github.com/FizaHamid/PtRFXplorer/issues>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" alt="footer"/>
</p>
