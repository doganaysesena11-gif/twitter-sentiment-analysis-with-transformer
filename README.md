# Sentiment Analysis on Tweets

## About the Project
This project performs **sentiment analysis** on tweets using the **Sentiment140 dataset**, which contains **1.6 million tweets** labeled as **positive or negative**. The goal is to classify tweets based on sentiment using a **Transformer-inspired neural network model** built in TensorFlow/Keras.

## Dataset
**Sentiment140 Dataset**  
- Source: [Sentiment140](http://help.sentiment140.com/for-students)  
- Total Tweets: 1,600,000  
- Sentiment Labels:  
  - `0` = Negative  
  - `1` = Positive (originally `4` in the dataset, converted to `1`)  

The dataset contains tweets collected via the Twitter API along with metadata such as tweet ID, date, user, and text.

## Methodology
- **Data Preprocessing:**  
  Tweets were cleaned and tokenized, then converted to fixed-length sequences for model input.  

- **Model Architecture:**  
  A **Transformer-like neural network** was used:  
  - Embedding layer to convert words into dense vectors  
  - Self-attention mechanism to capture relationships between words  
  - Feed-forward layers with residual connections  
  - Global average pooling  
  - Sigmoid output for binary classification  

- **Training:**  
  The model was trained on a sample of 50,000 tweets for faster experimentation with a validation split to monitor performance.

## Results
- **Training Accuracy:** ~81%  
- **Validation Accuracy:** ~78%  

Example prediction for a sample tweet:  
> "This movie is horrible and most people don't like this type but I love this movie"  
**Predicted Sentiment:** Neutral/Positive (0.45 probability for positive)  

> ⚠️ Note: The prediction is probabilistic; values closer to 1 indicate positive sentiment and values closer to 0 indicate negative sentiment.

## Key Highlights
- The model demonstrates how **attention-based networks** can be used for sentiment analysis on large-scale text data.  
- The pipeline is **scalable** for larger datasets and can be enhanced by increasing embedding dimensions or using a full dataset.  
- Designed for **learning purposes**, providing insight into Transformer-based sentiment analysis without relying on complex pretrained models.

## License
The Sentiment140 dataset is publicly available for academic purposes. The project methodology and descriptions can be freely used and adapted.
