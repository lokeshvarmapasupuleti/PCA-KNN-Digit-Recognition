PCA + KNN Handwritten Digit Recognition
<img width="2400" height="600" alt="step1_sample_images" src="https://github.com/user-attachments/assets/eca4c352-a741-4f00-a3e0-6e1ce50a94ed" />
<img width="1500" height="750" alt="step2_variance_curve" src="https://github.com/user-attachments/assets/05473f94-ed61-4117-84a3-772c44dfad45" />
<img width="1650" height="900" alt="step3_accuracy_vs_components" src="https://github.com/user-attachments/assets/59d1cf9a-629f-4833-aa17-f56b8ea83202" />
<img width="2700" height="450" alt="step4_reconstructions" src="https://github.com/user-attachments/assets/95323694-bff1-4da3-8d5e-c30ee2673ea5" />






About This Project
This project builds a Machine Learning pipeline that compresses handwritten digit images using PCA (Principal Component Analysis) and classifies them using KNN (K-Nearest Neighbors). The goal is to find the best number of PCA components that gives maximum accuracy with minimum features.

Dataset
PropertyDetailsNameOptical Recognition of Handwritten DigitsSourcesklearn.datasets.load_digits()Total Images1,797Image Size8x8 pixels = 64 featuresClassesDigits 0 to 9Training Set1,437 imagesTest Set360 images

What I Did

Loaded and visualized handwritten digit images
Scaled data using StandardScaler
Applied PCA and plotted cumulative explained variance curve
Tested n_components = 2, 5, 10, 20, 30, 40, 50, 64
Trained KNN (K=5) on each PCA-reduced dataset
Plotted accuracy vs components chart to find the sweet spot
Visualized digit reconstructions at different compression levels


Results
ComponentsVariance RetainedAccuracy221.77%55.28%541.71%89.72%1059.23%92.22%2079.60%96.39%3089.56%97.22%4095.18%97.50% ← SWEET SPOT5098.34%97.50%64100.00%97.50%

Key Findings

Sweet spot is n = 40 components
Retains 95.18% of variance using only 62.5% of original features
PCA + KNN achieves same accuracy as Raw KNN = 97.50%
Accuracy drops sharply below n = 20 (falls to 55.28% at n = 2)
PCA reduces feature space by 37% with zero loss in accuracy


Project Files
FileDescriptionpca_knn_digits.ipynbMain Jupyter Notebook with all codestep1_sample_images.pngSample handwritten digit imagesstep2_variance_curve.pngPCA cumulative explained variance curvestep3_accuracy_vs_components.pngAccuracy vs PCA components chartstep4_reconstructions.pngDigit reconstruction at different compressions

How to Run

Clone this repository

git clone https://github.com/lokeshvarmapasupuleti/PCA-KNN-Digit-Recognition.git

Install required libraries

pip install scikit-learn matplotlib numpy jupyter

Open the notebook

jupyter notebook pca_knn_digits.ipynb

Run all cells one by one using Shift + Enter


Tech Stack

Python 3.11
Scikit-learn
NumPy
Matplotlib
Jupyter Notebook


Author
Lokesh Varma Pasupuleti
Machine Learning Engineering Student
