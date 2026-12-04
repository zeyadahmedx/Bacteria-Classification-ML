# Bacterial Pathogenicity Prediction

## Overview
This project utilizes machine learning techniques to predict bacterial pathogenicity from DNA sequences. By employing Random Forest with k-mers and frequency Chaos Game Representation (fCGR), it aims to accurately classify pathogenic and non-pathogenic bacterial species.

## Key Features
- **Data Collection**: Automated scraping of accession IDs from GTDB and downloading of genomes from NCBI.
- **Preprocessing**: Cleaning sequences and extracting k-mers (`k=7`) and generating Chaos Game Representation (CGR) matrices.
- **Analysis**: Exploratory Data Analysis (EDA) using CGR plots, Multidimensional Scaling (MDS), and Principal Component Analysis (PCA).
- **Modeling**: Random Forest Classifier for binary classification.
- **Performance**: 10-fold Stratified CV mean accuracy of 90.0% (87.5% on the 80/20 holdout test split).

## Prerequisites
- **Python 3**
- **System Tools**: `curl`, `unzip` (required by the automated genome download scripts).
- **Python Libraries**: Listed in [`requirements.txt`](./requirements.txt).

## Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/zeyadahmedx/Bacteria-Classification-ML.git
   cd Bacteria-Classification-ML
   ```
2. Install the required Python packages:
   ```bash
   pip install -r requirements.txt
   ```

## Data Generation Pipeline

> **Note on Repository Hygiene:** Raw genome downloads (`patho_dataset/`, `non_dataset/`), processed FASTA files (`patho_target/`, `non_target/`, `patho_repr/`, `non_repr/`), and generated CGR plot images (`plots/`) are intentionally excluded from Git to keep the repository lightweight. You can reproduce the full dataset locally by running `data_collection.ipynb` using the committed species lists (`patho_labs.txt`, `non_labs.txt`) and GTDB curl scripts (`patho_curls/`, `non_curls/`).

### Step 1: Gather Accession IDs
The scraping notebooks (`data_scraping.ipynb`, `labels_scraping.ipynb`) collect bacterial species labels and accession IDs from Wikipedia and the [GTDB database](https://gtdb.ecogenomic.org/).
- You can re-run `data_scraping.ipynb` and `labels_scraping.ipynb` to gather fresh IDs.
- Pre-collected species lists and GTDB curl scripts are already included in `non_labs.txt`, `patho_labs.txt`, `non_curls/`, and `patho_curls/`.

### Step 2: Download & Prepare Genomes
Run `data_collection.ipynb` to download genomes from NCBI and construct fixed-length (`500,000` bp) species representatives:
1. `utilities.download_fasta(ids, subdir)` generates `script.sh`, downloads `.zip` genome archives via `curl`, extracts FASTA files, and cleans up temporary archives into `patho_dataset/` and `non_dataset/`.
2. The notebook cleans sequences into `patho_target/` and `non_target/`, and builds representative FASTA files in `patho_repr/` and `non_repr/`.

## Usage

### 1. Preprocessing and Feature Extraction
Open and run `main.ipynb`. This notebook handles the core pipeline:
- **Matrix Generation**: Converts representative DNA sequences (`patho_repr/`, `non_repr/`) into 7-mer CGR matrices.
- **Plotting**: Generates CGR plot images in `plots/patho/` and `plots/non_patho/`.

### 2. Model Training and Evaluation
Continue running cells in `main.ipynb` to:
- **Load Data**: Reads the generated CGR plots/matrices.
- **Dimensionality Reduction**: Performs MDS and PCA (via `utilities.py`) to visualize clusters and nucleotide-content correlations.
- **Train Model**: Trains and evaluates a Random Forest Classifier (10-fold Stratified CV and 80/20 train-test split).
- **Evaluation**: Outputs confusion matrices and accuracy scores.

## Project Structure
- `main.ipynb`: Primary notebook for feature extraction, EDA, training, and evaluation (with saved cell outputs).
- `data_collection.ipynb`: Notebook that downloads NCBI genomes from `patho_curls/` & `non_curls/` and builds `patho_repr/` & `non_repr/`.
- `data_scraping.ipynb`: Selenium notebook for collecting GTDB genome curl scripts.
- `labels_scraping.ipynb`: Notebook for scraping pathogenic bacterial species names from Wikipedia.
- `utilities.py`: Helper functions for FASTA I/O, CGR generation, MDS, NCBI downloads, and 3D plotting.
- `requirements.txt`: Python dependencies.
- `patho_labs.txt` & `non_labs.txt`: Pre-collected pathogenic and non-pathogenic species label lists.
- `patho_curls/` & `non_curls/`: Pre-collected GTDB curl scripts (`44` pathogenic, `10` non-pathogenic).
- `report.pdf`: Project report.
- `Presentation/`: Final presentation slides (`Presentation.pdf`, `Presentation.key`).

## Contributors
- Zeyad Ahmed
