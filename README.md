# Spotify Review Sentiment Analysis Using Deep Learning with Streamlit

## Project Description
This project leverages deep learning techniques to analyze sentiments in Spotify reviews. By utilizing state-of-the-art NLP models, it aims to evaluate user opinions and sentiments expressed in reviews, providing insights into customer satisfaction and preferences.

## Features
- **Sentiment Analysis**: Classifies reviews as positive, negative, or neutral.
- **User Interface**: Interactive dashboard built using Streamlit for visualizing results.
- **Model Training**: Capable of training various deep learning models on the sentiment analysis task.
- **Data Visualization**: Visual representation of sentiment distribution and trends.

## Installation
To set up the project, follow these steps:
1. Clone the repository:
   ```bash
   git clone https://github.com/Dines512/Spotify-review-Sentiment-analysis-using-Deep-learning-with-streamlit.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Spotify-review-Sentiment-analysis-using-Deep-learning-with-streamlit
   ```
3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## Usage
Run the Streamlit app:
```bash
streamlit run app.py
```
Visit `http://localhost:8501` in your web browser to access the application.

## Model Details
The project includes the following models for sentiment analysis:
- LSTM (Long Short-Term Memory)
- BERT (Bidirectional Encoder Representations from Transformers)
- FastText

The models are trained on a dataset comprising a diverse range of Spotify user reviews.

## Project Structure
```
Spotify-review-Sentiment-analysis-using-Deep-learning-with-streamlit/
│
├── app.py
├── models/
│   ├── lstm_model.h5
│   ├── bert_model.h5
│   ├── fasttext_model.bin
│   └── ...
├── requirements.txt
└── README.md
```
The directory structure includes the main application file, pre-trained models, and a requirements file for easy installation of dependencies.

---

### Note
This project is open-source and contributions are welcome!