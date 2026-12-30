 <div align="center">

![Iris Flower Classification — Machine Learning & ANN](assets/project-banner.svg)

# Iris Flower Classification using Machine Learning & ANN

**A practical classification project comparing a Scikit-learn Perceptron with a TensorFlow/Keras Artificial Neural Network.**

[![Live Dashboard](https://img.shields.io/badge/Live-Interactive%20Dashboard-19a88c?style=for-the-badge)](https://hkarya.github.io/iris-flower-classification-ml/)
[![Notebook](https://img.shields.io/badge/Open-Google%20Colab-f5a623?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/18XDQeHq0owS9XVaFjMGMbtRmoW9xiXso?usp=sharing)

</div>

## Project overview

The goal of this project is to classify an Iris flower into one of three species—**Setosa, Versicolor, or Virginica**—using four measurements. I explored the dataset, prepared the features, trained a traditional linear classifier and a small feed-forward neural network, and compared their performance on a held-out test set.

## Live project

- **Interactive dashboard:** https://hkarya.github.io/iris-flower-classification-ml/
- **Google Colab notebook:** https://colab.research.google.com/drive/18XDQeHq0owS9XVaFjMGMbtRmoW9xiXso?usp=sharing

## Dataset

The CSV in this repository is the classic Iris dataset, sourced from the [Seaborn example-data repository](https://github.com/mwaskom/seaborn-data/blob/master/iris.csv). The Iris dataset contains 150 observations, four numeric input features and one target column. The classes are balanced, with 50 observations per species.

| Feature | Description |
|---|---|
| `sepal_length` | Sepal length in centimetres |
| `sepal_width` | Sepal width in centimetres |
| `petal_length` | Petal length in centimetres |
| `petal_width` | Petal width in centimetres |
| `species` | Target class: setosa, versicolor, virginica |

![Dataset overview](assets/dataset-overview.svg)

## Workflow

1. Load the Iris CSV using Pandas.
2. Inspect data types, class balance and feature relationships.
3. Separate the four input features from the species target.
4. Encode the target labels.
5. Create a stratified 80:20 train-test split using `random_state=42`.
6. Fit `StandardScaler` on the training features and transform both train and test data.
7. Train and evaluate a Scikit-learn Perceptron.
8. One-hot encode the labels and train a TensorFlow/Keras ANN.
9. Compare test-set performance.

## Models and results

### Perceptron

- Scikit-learn `Perceptron(max_iter=1000, random_state=42)`
- **Test accuracy: 86.67%**
- Classification report and confusion matrix were generated for the 30-sample test set.

### Artificial Neural Network (ANN)

Architecture:

`4 inputs → Dense(16, ReLU) → Dense(8, ReLU) → Dense(3, Softmax)`

- Optimizer: Adam
- Loss: Categorical cross-entropy
- Training: 100 epochs, batch size 8
- Validation split: 10% of the training data
- **Test accuracy: 93.33%**
- **Test loss: 0.1312**

![Model test accuracy comparison](assets/model-performance.svg)

### Perceptron confusion matrix

![Perceptron confusion matrix](assets/perceptron-confusion-matrix.svg)

The ANN achieved higher test accuracy in this experiment. This is a result on one small held-out split, not a guarantee that an ANN will outperform a Perceptron on every dataset or split.

## Technologies used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- TensorFlow and Keras
- Google Colab
- Git and GitHub Pages

## Run locally

1. Clone this repository:

   ```bash
   git clone https://github.com/hkarya/iris-flower-classification-ml.git
   cd iris-flower-classification-ml
   ```

2. (Recommended) Create and activate a virtual environment.

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open `iris_classification.ipynb` in Jupyter or Google Colab. Keep `iris.csv` in the notebook's working directory, then run the cells.

5. Open `index.html` in a browser to explore the interactive dashboard.

## Repository structure

```text
iris-flower-classification-ml/
├── assets/
│   ├── project-banner.svg
│   ├── dataset-overview.svg
│   ├── model-performance.svg
│   └── perceptron-confusion-matrix.svg
├── iris.csv
├── iris_classification.ipynb
├── index.html
├── requirements.txt
└── README.md
```

## Key learning

This project provided practical experience with exploratory data analysis, target encoding, feature scaling, stratified splitting, classical classification, neural-network architecture, training and model evaluation.

## Author

**Hari Krishan Jaidiya**  
B.Tech, Computer Science

- GitHub: https://github.com/hkarya
- Portfolio dashboard: https://hkarya.github.io/iris-flower-classification-ml/

---

*Project developed for hands-on learning and portfolio demonstration. Results are specific to the saved experiment and may vary with different environments or training runs.*
