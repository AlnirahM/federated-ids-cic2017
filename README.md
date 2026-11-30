# Federated Intrusion Detection Across Mobile Operators

### Performance and robustness against poisoned updates (simulation on CIC-IDS2017)

Course project (Wireless and Mobile Network Security).
Authors: Alnirah Mohammed Alqahtani, Fatima Nasser Alshahrani, Reem Khalaf Alharthi | Supervisor: <Dr. Fatimah Saeed Al Hafiz> | Department of Computer and Artificial Intelligence / University of Bisha.

## What this project does

Three simulated mobile operators (A, B, C) each hold part of the traffic. We compare:

1. **Centralized** model (all data pooled; shown only as a reference, not allowed in practice),
2. **Local** models (each operator alone), and
3. **Federated** model (FedAvg; only model weights are shared).

We then test robustness when **one operator is malicious**
(label flipping and model-update poisoning) and evaluate a **coordinate-wise median** defence.

Research questions:

1. How does the detection performance of a federated intrusion detection model compare with that of a centrally trained model when training data are distributed across three simulated telecommunications operators?
2. How do label-flipping and model-update poisoning attacks affect the detection performance of a federated intrusion detection model trained across three simulated telecommunications operators?

## Data (not included in this repository)

* **CIC-IDS2017**, Canadian Institute for Cybersecurity, University of New Brunswick
https://www.unb.ca/cic/datasets/ids-2017.html
* File used: `MachineLearningCSV.zip` (235.1 MB), MD5 `4f83860afbf29cac8163854095bf6cf7`
* Captured 3-7 July 2017 in a controlled testbed with simulated users (not production operator traffic).
* Licence: the dataset page names no specific licence; it is available to researchers and
asks users to cite: Sharafaldin, Habibi Lashkari, Ghorbani, "Toward generating a new intrusion
detection dataset and intrusion traffic characterization", ICISSP 2018.
* Download date: <11/6/2026>

## How to run

Tested with Python 3.13.5.

1. Put `MachineLearningCSV.zip` next to the notebooks (same folder).
2. Install packages: `pip install -r requirements.txt`
3. Run the notebooks in order:
   * `01_data_preparation.ipynb`: reads the 8 CSV files, cleans them (inf/NaN, duplicates), adds `family` and `binary` columns, saves `data/processed/cic_clean.parquet`.
   * `02_split_operators.ipynb`: holds out a 20% global test set (stratified) and splits the rest across operators A/B/C (non-IID).
   * `03_baselines.ipynb`: centralized / local / FedAvg baselines, attacks, median defence, sensitivity analysis and ablation. Each result is saved to `results/*.csv`.
   * `04_report_tables_figures.ipynb`: regenerates the summary tables and the defence figure from `results/*.csv` (runs in seconds, no training).
4. All experiments use fixed seeds (42-46) and report mean ± std over 5 seeds.

## Main settings

MLP 78-64-32-1 (ReLU), Adam (lr 1e-3), batch 1024, positive-class weight 10.
FedAvg: 15 rounds x 1 local epoch; centralized/local: 5 epochs.
Attacks: label flipping and model-update poisoning. The attacker is Operator C in the main experiments; Operator A is used in a supplementary experiment (`results/attacker_A.csv`).

## Folder layout

```
01_data_preparation.ipynb       # download check, cleaning, labelling (CIC-IDS2017)
02_split_operators.ipynb        # stratified test set + non-IID split into operators A/B/C
03_baselines.ipynb              # centralized, local, FedAvg, attacks, median defence
04_report_tables_figures.ipynb  # regenerates summary tables and the defence figure
results/                        # CSV tables and figures produced by the notebooks
data/                           # created locally (ignored by git)
requirements.txt                # pinned package versions
```

## Limitations

Lab-captured data and simulated operators; one attacker out of three; a single small model;
rare attack families (Web, Bot) are unstable in the federated setting.

