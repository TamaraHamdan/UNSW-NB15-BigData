# UNSW-NB15 Big Data: Network Intrusion Detection

**Students:** Tamara Hamdan and Shahd Al-Qadiri  
**Instructor:** Dr. Emma Qumsiyeh  
**Course:** Big Data, Palestine Ahliya University

## Notebooks

1. `01_Data_Preprocessing_Final.ipynb` — read, clean and explore the network traffic dataset.
2. `02_Model_Preparation_Final.ipynb` — train/validation/test split, leakage checks, feature transformation and class weights.
3. `03_Model_Training_and_Evaluation_Final.ipynb` — five algorithms, baseline and weighted comparisons, validation-based selection, final test reporting, feature importance and ablation.

## Viewing and running
The notebooks include recorded outputs from the original experiment. View them directly on GitHub or open them in Google Colab. Re-running requires the original dataset and sufficient memory/time. Place the four original CSV files and feature-description CSV in `/content/drive/MyDrive/UNSW_NB15_BigData_Project`. Run notebooks 01 and 02 in order. Notebook 03 defaults to loading saved checkpoints and result tables; to train from scratch after preparing the data, set `RETRAIN = True` in its first code cell. Read the notebook's run-mode notes before proceeding. Recorded results and fresh runs are distinguished explicitly.

The dataset and trained model checkpoints are not included.

**Dataset:** UNSW-NB15, UNSW Canberra — https://doi.org/10.26190/5d7ac5b1e8485
