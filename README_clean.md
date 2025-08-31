# Enhancing Sentiment Classification with LSTMs

This project focuses on enhancing sentiment analysis performance by implementing three variations of LSTM-based models on the IMDb dataset. The work builds on a simple RNN architecture and compares its results with the following:

1. **LSTM** – Replacing the vanilla RNN with a single-layer LSTM.
2. **Bidirectional LSTM** – Utilizing both past and future context for improved accuracy.
3. **Multilayer LSTM** – Stacking multiple LSTM layers to extract more complex features.

## 🧾 Description

This project was developed to explore the power of Long Short-Term Memory (LSTM) networks for sentiment classification. The models were trained and evaluated on the IMDb movie review dataset, and their performances were compared based on accuracy metrics.

## 📁 Files

- `Enhancing_Sentiment_Classification_with_LSTMs.ipynb` – Jupyter Notebook with all model implementations, training, and evaluation.

## 📊 Performance Summary

| Model                | Training Accuracy | Test Accuracy |
|---------------------|-------------------|---------------|
| LSTM                | 99.71%            | 80.97%        |
| Bidirectional LSTM  | 99.91%            | 80.84%        |
| Multilayer LSTM     | 97.84%            | 81.34%        |

## ▶️ Run in Google Colab

You can run the notebook using the following link:  
[Open in Colab](https://colab.research.google.com/drive/15EKrJE5i1t_bqqtOVenNh5FdNh14jbQ0?usp=sharing)
