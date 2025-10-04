
# Sentiment Stock Prediction

A compact Python project that predicts short-term stock movement by combining historical price data with news sentiment features. It includes a trained model, example data, an exploratory notebook, and a small Streamlit demo for interactive inspection.

## Contents

- `data/` — sample datasets used for training and examples (e.g. `netflix_stock_data.csv`).
- `raw_news/` — raw news articles used to derive sentiment features.
- `models/stock_model.pkl` — serialized trained model (scikit-learn compatible pickle).
- `notebooks/exploratory_analysis.ipynb` — EDA and modeling notes.
- `scripts/streamlit_app.py` — minimal Streamlit app to demo predictions and visualizations.
- `requirements.txt` — Python dependencies.

## Quick start

1. Create a virtual environment and install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Run the Streamlit demo locally:

```powershell
streamlit run scripts/streamlit_app.py
```

3. Open the provided notebook for exploratory analysis: `notebooks/exploratory_analysis.ipynb`.

## Model

The trained model is included at `models/stock_model.pkl`. It was serialized with Python's `pickle` and expects the same feature columns used during training (see the notebook for feature engineering steps). If you retrain or modify features, re-serialize a new model to this path.

## Project notes

- This project combines price-based features with sentiment extracted from news to predict short-term stock direction. It is intended as an educational/demo project, not financial advice.
- See `notebooks/exploratory_analysis.ipynb` for data preparation, feature engineering, training, and evaluation details.

## Running training (optional)

If you'd like to retrain the model, implement a training script that reads `data/`, performs feature engineering (copy logic from the notebook), trains a scikit-learn model, and saves it to `models/stock_model.pkl`.

Example (pseudo-steps):

```powershell
# 1. Prepare data and extract sentiment features
# 2. Train model (scikit-learn)
# 3. Save with pickle to models/stock_model.pkl
```

## Troubleshooting

- If Streamlit can't import a package, ensure you're using the virtual environment and that `pip install -r requirements.txt` completed without errors.
- If the demo can't find `models/stock_model.pkl`, confirm the file exists and has correct read permissions.

## License

Feel free to use and adapt this code for learning and experimentation. No explicit license is included—add one if you plan to publish.

## Contact

For questions about the code, open an issue or contact the repository owner.
