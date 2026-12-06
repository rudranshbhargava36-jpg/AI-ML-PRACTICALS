# Machine Learning Lab Practicals (1–15)

A complete collection of 15 Machine Learning lab experiments implemented in **Python** and written for **Google Colab**. The code is kept simple and well commented, so it is easy to read and easy to explain, with short viva questions and answers for each experiment.

> **Name:** Rudransh Bhargava  
> **ERP No.:** 0241BTCS044  
> **Course:** Machine Learning Lab  
> **College:** Doon Business School

---

## 📂 Repository Structure

```
├── ML_Lab_Practicals.ipynb              # Experiments 1 – 10
├── ML_Lab_Practicals_11_to_15.ipynb     # Experiments 11 – 15
└── README.md
```

## 🚀 How to Run

1. Open [Google Colab](https://colab.research.google.com).
2. Choose **File → Open notebook → GitHub tab**, paste this repository's URL, and select a notebook.  
   (Or download the `.ipynb` file and use **File → Upload notebook**.)
3. Click **Runtime → Run all**.
4. For Experiments 12–15 (TensorFlow/Keras), a GPU is recommended: **Runtime → Change runtime type → T4 GPU**.

**Open directly in Colab** (replace `YOUR_USERNAME` and `YOUR_REPO`):

| Notebook | Link |
|---|---|
| Experiments 1–10 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rudranshbhargava36-jpg/AI-ML-PRACTICALS/blob/main/ML_Lab_Practicals.ipynb) |
| Experiments 11–15 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rudranshbhargava36-jpg/AI-ML-PRACTICALS/blob/main/ML_Lab_Practicals_11_to_15.ipynb) |

---

## 📋 List of Practicals

| S.No. | Experiment | Dataset | Key Concepts |
|:---:|---|---|---|
| 1 | Introduction to Python Libraries for ML | Iris | NumPy arrays and operations, Pandas data inspection, Matplotlib plots |
| 2 | Exploratory Data Analysis | California Housing | Histograms, box plots, distributions, outlier detection (IQR rule), skewness |
| 3 | Data Preprocessing & Feature Engineering | Titanic | Missing values, duplicates, label and one-hot encoding, normalization, standardization |
| 4 | Correlation Analysis & Data Visualization | California Housing | Correlation matrix, heatmap, pair plot, strong positive and negative correlations |
| 5 | Linear & Polynomial Regression | California Housing | Simple, multiple and polynomial regression; MAE, MSE, RMSE, R² |
| 6 | Logistic Regression & k-Nearest Neighbour | Breast Cancer | Confusion matrix, accuracy, precision, recall, F1-score, effect of different k |
| 7 | Decision Tree Classification | Breast Cancer | Tree visualization, classifying new samples, classification metrics |
| 8 | Naïve Bayes Classification | Iris | Gaussian Naïve Bayes, confusion matrix and evaluation metrics |
| 9 | K-Means Clustering | Iris | Elbow method, choosing k, cluster and centroid visualization |
| 10 | Principal Component Analysis (PCA) | Iris | Reducing 4 features to 2, explained variance, effect of dimensionality reduction |
| 11 | Model Improvement & Ensemble Learning | Breast Cancer | Train-test split, k-fold cross-validation, GridSearchCV, Random Forest |
| 12 | Artificial Neural Network | Breast Cancer | Keras ANN, forward propagation, training and evaluation |
| 13 | Convolutional Neural Network | MNIST | Image preprocessing, Conv2D, pooling, CNN classification, confusion matrix |
| 14 | Autoencoder | MNIST | Encoder–decoder, image compression and reconstruction |
| 15 | RNN/LSTM & Generative AI (GAN) | IMDB, MNIST | LSTM text classification, GAN generator and discriminator |

---

## 🛠️ Technologies Used

- **Language:** Python 3
- **Environment:** Google Colab
- **Data & Visualization:** NumPy, Pandas, Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Deep Learning:** TensorFlow / Keras

## 📊 Datasets

All datasets are built in or load automatically, so you don't have to download anything:

- **Iris**, **Breast Cancer**, **California Housing**: from `scikit-learn`
- **Titanic**: from `seaborn`
- **MNIST**, **IMDB**: from `tensorflow.keras.datasets`

---

## 📖 Experiment Summaries

### Part 1 – Data Handling and Analysis (Experiments 1–4)
Covers the basics of working with data: creating arrays with NumPy, loading and inspecting data with Pandas, and plotting with Matplotlib. It then performs EDA on the California Housing dataset, cleans and scales real-world data, and uses correlation heatmaps and pair plots to find relationships between features.

### Part 2 – Supervised Learning (Experiments 5–8)
Implements regression models (simple, multiple and polynomial) evaluated using MAE, MSE, RMSE and R². Classification models (Logistic Regression, KNN, Decision Tree and Naïve Bayes) are evaluated using the confusion matrix, accuracy, precision, recall and F1-score.

### Part 3 – Unsupervised Learning (Experiments 9–10)
Uses K-Means clustering with the Elbow Method to find the best number of clusters, and PCA to reduce the Iris dataset from four features to two while keeping about 95.8% of the variance.

### Part 4 – Model Improvement (Experiment 11)
Compares a Decision Tree with a Random Forest using cross-validation, then tunes hyperparameters with GridSearchCV and reports performance before and after improvement.

### Part 5 – Deep Learning (Experiments 12–15)
Builds an ANN, a CNN for image classification, an Autoencoder for compression and reconstruction, an LSTM for sentiment analysis, and a GAN that generates handwritten digits from random noise.

---

## 🎯 Learning Outcomes

After completing these practicals, you will be able to:

- Load, clean, explore and visualize datasets using Python libraries.
- Apply preprocessing techniques such as encoding and feature scaling.
- Build and evaluate regression, classification and clustering models.
- Reduce dimensionality with PCA and improve models with cross-validation, GridSearchCV and ensembles.
- Design and train neural networks (ANN, CNN, Autoencoder, LSTM, GAN) using TensorFlow/Keras.
- Choose the right evaluation metric for a given problem.

---

## 📝 Notes

- Every experiment contains **commented code** and a **viva Q&A** section.
- Results may vary slightly between runs for deep learning experiments because of random weight initialization.
- Training times on Colab: the CNN takes about 1–2 minutes and the GAN about 3–5 minutes on a T4 GPU. Reduce `epochs` or `steps` to run faster.

## 🤝 Contributing

Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## 📜 License

This project is for educational purposes. You may add an open-source license such as MIT if you want to share it publicly.

---

⭐ If you find this repository helpful, please give it a star!
