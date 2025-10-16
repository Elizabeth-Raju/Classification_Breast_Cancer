# Breast Cancer Classification Project

## Objective
The main goal of this project is to use **supervised machine learning** to classify whether a breast tumor is **malignant (cancerous)** or **benign (non-cancerous)**.  
The dataset used is the **Breast Cancer dataset** from the `sklearn` library.

## Dataset
- The dataset is included in the **Scikit-learn** library (`load_breast_cancer()`).
- It contains **569 samples** and **30 features** describing different measurements of breast cell nuclei.
- The target variable has two classes:
  - `0` = malignant  
  - `1` = benign  

## Steps Performed

### 1. Data Loading and Preprocessing
- Loaded the breast cancer dataset from sklearn.
- Checked for missing values (none found).
- Used **StandardScaler** to normalize the data so that all features have similar scales.
- Split the dataset into **80% training** and **20% testing** sets.

### 2. Implemented Five Classification Algorithms
| Algorithm | Description |
|------------|----------------------------------|
| **Logistic Regression** | Draws a line that separates the two classes and gives probabilities for predictions. |
| **Decision Tree Classifier** | Makes decisions by asking yes/no questions like a flowchart. |
| **Random Forest Classifier** | Builds many decision trees and takes a majority vote — reduces overfitting. |
| **Support Vector Machine (SVM)** | Finds the best boundary that separates the two classes with maximum margin. |
| **k-Nearest Neighbors (k-NN)** | Looks at nearby points (neighbors) to decide which class a new point belongs to. |

### 3. Model Comparison
- Calculated the **accuracy** for each model.
- Compared their performances using the test data.

| Model |  Accuracy |
|--------|-----------------------------|
| Logistic Regression | **97.37%** |
| Decision Tree | 94.74% |
| Random Forest | 96.49% |
| SVM | **97.37%** |
| k-NN | 94.74% |

## Results and Discussion
- **Best Model:** Support Vector Machine (SVM) — it gave the highest accuracy and handled the data very well.  
- **Least Performing Model:** Decision Tree — it overfitted the data slightly.  
- Overall, all models performed well, showing that this dataset is quite clean and easy to classify.

## Technologies Used
- Python  
- Scikit-learn  
- Pandas  
- NumPy  
- Matplotlib 


