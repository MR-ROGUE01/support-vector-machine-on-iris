# 🌸 Support Vector Machine on Iris Dataset

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📖 Overview

This project demonstrates the implementation of a **Support Vector Machine (SVM)** classifier using the **Iris Dataset**. The workflow includes data preprocessing, feature scaling, model training, prediction, evaluation, confusion matrix visualization, and 3D data visualization.

The project compares:

* SVM with **RBF Kernel** using all 4 features
* SVM with **Linear Kernel** using 3 features

---

## 📊 Dataset Information

The Iris dataset is one of the most popular datasets in machine learning.

### Features

* Sepal Length (cm)
* Sepal Width (cm)
* Petal Length (cm)
* Petal Width (cm)

### Target Classes

* Setosa
* Versicolor
* Virginica

### Dataset Size

* Total Samples: 150
* Features: 4
* Classes: 3

---

## ⚙️ Project Workflow

```text
Iris Dataset
      │
      ▼
Train-Test Split
      │
      ▼
Feature Scaling
(StandardScaler)
      │
      ▼
SVM Training
      │
      ▼
Prediction
      │
      ▼
Evaluation
      │
      ▼
Visualization
```

---

## 🛠️ Technologies Used

* Python
* NumPy
* Pandas
* Scikit-Learn
* Matplotlib

---

## 🤖 Models Used

### Model 1

* Algorithm: Support Vector Machine
* Kernel: RBF
* Features Used: 4

### Model 2

* Algorithm: Support Vector Machine
* Kernel: Linear
* Features Used: 3

---

## 📈 Results

### Model 1: RBF Kernel (4 Features)

| Metric    | Score   |
| --------- | ------- |
| Accuracy  | 100.00% |
| Precision | 100.00% |
| Recall    | 100.00% |
| F1-Score  | 100.00% |

Confusion Matrix:

```text
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]
```

---

### Model 2: Linear Kernel (3 Features)

| Metric                   | Score  |
| ------------------------ | ------ |
| Accuracy                 | 93.33% |
| Precision (Weighted Avg) | 94.44% |
| Recall (Weighted Avg)    | 93.33% |
| F1-Score (Weighted Avg)  | 93.27% |

Confusion Matrix:

```text
[[10  0  0]
 [ 0 10  0]
 [ 0  2  8]]
```

---

## 📷 Visualizations

### Included Visualizations

* Confusion Matrix
* 3D Iris Dataset Visualization
* Classification Metrics

---

## 🎯 Key Learnings

* Understanding Support Vector Machines (SVM)
* Data preprocessing and feature scaling
* Classification using different kernels
* Model evaluation using accuracy, precision, recall, and F1-score
* Data visualization with Matplotlib

---

## 🚀 How to Run

```bash
git clone https://github.com/MR-ROGUE01/support-vector-machine-on-iris.git

cd support-vector-machine-on-iris

pip install numpy pandas scikit-learn matplotlib

jupyter notebook
```

Open the notebook and run all cells.

---

## 📌 Conclusion

The RBF Kernel achieved perfect classification accuracy on the Iris dataset, while the Linear Kernel achieved strong performance with fewer features. The project demonstrates the effectiveness of Support Vector Machines for multi-class classification tasks.

---

## 👨‍💻 Author

**Raj Kumar**

B.Tech CSE (AI & ML)

Amity University Jharkhand
