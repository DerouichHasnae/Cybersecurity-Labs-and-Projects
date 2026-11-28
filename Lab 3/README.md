
# M115 Lab 3 – Network Intrusion Detection

## Project Overview

This project focuses on network intrusion detection using Machine Learning techniques. The objective is to classify network traffic as either **Normal** or **Attack** using the UNSW-NB15 dataset.

The project was developed as part of the M115 – AI & Intelligent Systems module at ENSIASD, Ibn Zohr University.

## Dataset

- **Dataset:** UNSW-NB15
- **Task:** Binary classification
- **Target column:** `label`
- **Classes:** Normal (0) and Attack (1)

The dataset contains network traffic information, including packet statistics, connection duration, protocols, and other traffic-related features.

**Note:** The dataset files are not included in this repository. Download the dataset separately and update the file paths in the notebook before running it.

## Project Workflow

The notebook is organized into the following tasks:

### 1. Data Exploration
- Load and inspect the dataset.
- Analyze class distribution.
- Check missing values and duplicate records.
- Visualize important numerical features.
- Study correlations, skewness, and kurtosis.

### 2. Data Preprocessing
- Remove irrelevant columns and identifiers.
- Create new network traffic features.
- Encode categorical variables.
- Apply transformations and feature scaling.
- Build a preprocessing pipeline to avoid data leakage.

### 3. K-Nearest Neighbors (KNN)
- Implement KNN using a Scikit-learn pipeline.
- Test different values of k.
- Compare F1-scores using cross-validation.
- Visualize the relationship between k and model performance.

### 4. Support Vector Machines (SVM)
- Implement Linear SVM and RBF SVM.
- Tune model hyperparameters.
- Analyze support vectors.
- Compare both models using F1-score and ROC-AUC.

### 5. Multilayer Perceptron (MLP)
- Train an MLP classifier.
- Use early stopping to limit unnecessary training.
- Analyze the training loss curve.

### 6. Model Evaluation
- Compare the selected models using:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - ROC-AUC
  - Log-Loss
- Visualize confusion matrices and ROC curves.
- Compare training and inference performance.

### 7. Discussion
Interpret the experimental results and discuss the strengths and limitations of the different models.

## Technologies and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Repository Structure

```text
M115-Lab3-Network-Intrusion-Detection/
│
├── M115_Lab3_Completed.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Install the required libraries:

```bash
py -m pip install numpy pandas matplotlib seaborn scikit-learn scipy
```

3. Download the UNSW-NB15 dataset.

4. Update the dataset paths in the notebook.

5. Open the notebook using Jupyter:

```bash
jupyter notebook
```

6. Run all cells from top to bottom.

## Experimental Note

To keep the execution time manageable, some models were trained using stratified subsets of the training data and reduced cross-validation settings. Therefore, the experiments are intended as a practical comparison of the selected algorithms rather than a complete search over every parameter configuration.

## Author

**Hasnae Derouich**

Master's in Intelligent Systems and Cyber Defense  
ENSIASD – Ibn Zohr University

**Academic Year:** 2026–2027
