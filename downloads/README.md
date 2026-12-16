# Iris Flower Classifier

A reproducible first machine-learning experiment comparing a most-frequent-class baseline, k-nearest neighbours, and a decision tree on scikit-learn's Iris dataset.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/littlepasluv/iris-flower-classifier/blob/main/iris_flower_classifier.ipynb)

> **If the badge does not open:** check that the repository is named `iris-flower-classifier`, that it is public, and that your default branch is `main` (change `main` to `master` if yours is different).

## What is included

- `iris_flower_classifier.ipynb` — the complete, executed notebook with printed outputs, charts, and confusion matrices.
- `requirements.txt` — the Python packages needed to run the notebook locally.

## How to run in Google Colab

**Fastest:** click the **Open In Colab** badge at the top of this page.

Or do it by hand:

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and select `iris_flower_classifier.ipynb`.
3. Choose **Runtime → Restart session and run all** to verify every cell runs from top to bottom.
4. To submit a Colab link, choose **Share → General access → Anyone with the link → Viewer**.

No separate dataset download is needed: `sklearn.datasets.load_iris` supplies the data.

## How to run locally

```bash
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook iris_flower_classifier.ipynb
```

Run all cells from top to bottom. The notebook has also been saved with its executed outputs so the results can be read without running it.

## Method

- **Data:** 150 flowers, four measurements in centimetres, and three equally represented species (50 each).
- **Split:** 80% training (120 samples) and 20% testing (30 samples), with `random_state=42` and stratification by species.
- **Baseline:** `DummyClassifier(strategy="most_frequent")`.
- **Models:** `KNeighborsClassifier(n_neighbors=5)` and `DecisionTreeClassifier(random_state=42)`.
- **Evaluation:** accuracy and confusion matrices on the held-out test set. The test set is never used for training or hyperparameter selection.

## Results (test set)

| Model | Test accuracy | Correct / 30 |
|---|---:|---:|
| Baseline (most frequent) | 33.33% | 10 |
| k-nearest neighbours (k = 5) | 100.00% | 30 |
| Decision tree | 93.33% | 28 |

### Chosen model's confusion matrix

The k-NN model's test-set confusion matrix (rows are actual species; columns are predicted species):

| Actual \ Predicted | Setosa | Versicolor | Virginica |
|---|---:|---:|---:|
| Setosa | 10 | 0 | 0 |
| Versicolor | 0 | 10 | 0 |
| Virginica | 0 | 0 | 10 |

The notebook displays labelled confusion matrices for both learned models.

## Conclusion

I would choose the **k-nearest neighbours model with k = 5** because it achieved the highest test accuracy: 100%, compared with 93.33% for the decision tree. Its classification rule is intuitive—an unseen flower is labelled using the five most similar training flowers—and it needed no hyperparameter search on the test set. Both learned models substantially outperformed the 33.33% most-frequent-class baseline, showing that the measurements contain useful class information. However, the test set contains only 30 flowers, so this perfect score should not be treated as proof of perfect performance on new data.
