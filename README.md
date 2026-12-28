# Handwritten digit recognition (0-9)

Recognition of handwritten digits (MNIST) with a CNN, compared with a classical approach (HOG + LBP features, PCA, SVM).

## Run

In Google Colab: open `homework.ipynb`, choose a GPU runtime, then **Runtime > Run all**.

Locally (Python 3.13 was used):

```bash
pip install -r requirements.txt
jupyter notebook homework.ipynb
```

The dataset downloads automatically through Keras. No account is needed.

## Protocol

- Split: 55,000 training / 5,000 validation (stratified) / 10,000 test
- Seeds: 42 for the split and classical models; 1, 2 and 3 for the CNN
- Results may differ slightly between runs, especially on a GPU

## Test results (macro F1)

| Model | Score |
|---|---|
| CNN with augmentation (mean of 3 seeds) | 0.9927 |
| HOG + LBP + SVM | 0.9837 |
