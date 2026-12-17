
# Tomato Leaf Disease Detection Using Deep Learning
## Group Members
- Zainab Imran
- Muhammad Zaka
- Muhammad Sher
## Project Overview
This project focuses on preparing a tomato leaf image dataset for multi-class disease classification using deep learning. It includes exploratory data analysis (EDA), data cleaning, preprocessing, feature analysis, and baseline classification.

## Dataset
- **Source:** [Kaggle – Tomato Dataset V2](https://www.kaggle.com/datasets/zunorain/tomato-dataset-v2)
- **Total valid images:** 30,609
- **Number of classes:** 10
- **Image format:** RGB
- **Image dimensions:** 256 × 256 pixels

## Repository Contents
- `tomato_leaf_detection.ipynb` – Google Colab/Jupyter notebook.
- `train_data.csv` – Training image paths and labels.
- `test_data.csv` – Testing image paths and labels.
- `label_mapping.csv` – Mapping of disease names to encoded labels.
- `baseline_results.csv` – Majority-class baseline performance.

## Preprocessing
The project includes:
- Removal of one corrupted image.
- Stratified train-test splitting.
- Label encoding.
- Pixel normalization (0–1).
- Missing-value analysis.
- Outlier detection.
- Data augmentation demonstration.

## Baseline Results
The majority-class baseline achieved:
- Accuracy: 10.49%
- Macro Recall: 10.00%

## Requirements
Python 3.x

Main libraries:
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Pillow
- Scikit-learn
- TensorFlow

## How to Run
1. Download the dataset from the Kaggle link above.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required libraries if they are not already available.
4. Extract the dataset and update its folder path if necessary.
5. Run the notebook cells from beginning to end.

## Dataset Note
The CSV files contain image paths and encoded disease labels. The original image dataset must be downloaded separately from Kaggle.

