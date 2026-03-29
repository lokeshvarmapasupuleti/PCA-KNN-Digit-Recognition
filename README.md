# PCA + KNN Handwritten Digit Recognition Pipeline

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.7.2-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 📌 Project Overview
A Machine Learning pipeline that applies **Principal Component Analysis (PCA)** 
for dimensionality reduction on handwritten digit images, followed by 
**K-Nearest Neighbors (KNN)** classification to study the 
accuracy-dimension trade-off and find the optimal feature subspace.

---

## 🎯 Objective
- Reduce 64-dimensional pixel features to a compact PCA subspace
- Train KNN classifier on reduced features
- Find the **sweet spot** between compression and accuracy

---

## 📊 Dataset
| Property | Value |
|---|---|
| Name | Optical Recognition of Handwritten Digits |
| Source | sklearn.datasets.load_digits() |
| Total Images | 1,797 |
| Image Size | 8x8 pixels = 64 features |
| Classes | 0 to 9 (10 digits) |
| Train Split | 1,437 images (80%) |
| Test Split | 360 images (20%) |

---

## 🔬 Methodology
1. Load and visualize handwritten digit images
2. Scale data using StandardScaler
3. Apply PCA and plot cumulative explained variance curve
4. Test n_components = 2, 5, 10, 20, 30, 40, 50, 64
5. Train KNN (K=5) on each PCA-reduced dataset
6. Plot accuracy vs n_components to find optimal dimensionality
7. Visualize reconstructed digits at different compression levels

---

## 📈 Results

| Components | Variance Retained | Accuracy |
|---|---|---|
| 2 | 21.77% | 55.28% |
| 5 | 41.71% | 89.72% |
| 10 | 59.23% | 92.22% |
| 20 | 79.60% | 96.39% |
| 30 | 89.56% | 97.22% |
| **40** | **95.18%** | **97.50% ⭐ SWEET SPOT** |
| 50 | 98.34% | 97.50% |
| 64 | 100.00% | 97.50% |

---

## 🎯 Key Findings
- **Sweet Spot: n=40 components**
- Retains **95.18% variance** using only **62.5% of features**
- PCA + KNN matches Raw KNN accuracy of **97.50%**
- Accuracy collapses **below n=20** (drops to 55.28% at n=2)
- **37% reduction** in feature space with zero accuracy loss
- Total accuracy range across components: **42.22%**

---

## 🛠️ Tech Stack
- **Language:** Python 3.11
- **Libraries:** Scikit-learn, NumPy, Matplotlib
- **Environment:** Jupyter Notebook
- **Dataset:** sklearn built-in Digits dataset

---

## 📁 Project Structure
```
PCA-KNN-Digit-Recognition/
├── pca_knn_digits.ipynb              ← Main Jupyter Notebook
├── step1_sample_images.png           ← Sample digit visualizations
├── step2_variance_curve.png          ← PCA cumulative variance curve
├── step3_accuracy_vs_components.png  ← Accuracy vs components chart
└── step4_reconstructions.png         ← Digit reconstruction quality
```

---

## 🚀 How to Run
1. Clone the repository:
```bash
   git clone https://github.com/lokeshvarmapasupuleti/PCA-KNN-Digit-Recognition.git
```
2. Install dependencies:
```bash
   pip install scikit-learn matplotlib numpy jupyter
```
3. Open Jupyter Notebook:
```bash
   jupyter notebook pca_knn_digits.ipynb
```
4. Run all cells sequentially

---

## 👨‍💻 Author
**Lokesh Varma Pasupuleti**  
Machine Learning Engineering Student
```




