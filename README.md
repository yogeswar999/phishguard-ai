# phishguard-ai
# PhishGuard AI

Phishing website detection using machine learning.

## How it works
- Cleans each URL (removes `https://` and `www.`)
- Converts it into character-level TF-IDF features
- Trains Logistic Regression and Naive Bayes, then keeps the more accurate one
- Shows a risk level: Low Risk, Suspicious or High Risk
- Skips the model for a small list of trusted domains

## Dataset
[Malicious URLs Dataset](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset) from Kaggle.
Only the `benign` and `phishing` classes are used.

## How to run
1. Open the `.ipynb` notebook in Google Colab.
2. Run the cells from top to bottom.
3. Enter a URL to check it, or type `exit` to stop.

## Limitations
The model looks only at the URL text, not the page content.
It can give wrong results and is not a guarantee of safety.

## Tools
Python, pandas, scikit-learn, matplotlib, Google Colab
