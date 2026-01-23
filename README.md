# Sunspot Forecasting

This repository contains a time-series forecasting project focused on predicting monthly sunspot activity using both classical statistical models and deep learning approaches.

The project explores how traditional time-series methods compare with neural network–based models when applied to long-term historical sunspot data. Emphasis is placed on data preprocessing, model implementation, and quantitative evaluation of forecasting performance.

## Dataset

The project uses historical monthly sunspot count data.

- Data type: Univariate time series
- Frequency: Monthly observations
- Domain: Solar activity

The dataset is split chronologically into training and testing sets to preserve the temporal structure of the data.

## Methods

The following forecasting approaches are implemented and evaluated:

### Classical Time-Series Models
- ARIMA
- Holt–Winters Exponential Smoothing
- Seasonal Naïve baseline

### Deep Learning Models
- Long Short-Term Memory (LSTM)
- Convolutional Neural Network (CNN) for time-series forecasting

## Evaluation

Model performance is evaluated using:
- Root Mean Squared Error (RMSE)
- Visual comparison of predicted versus actual sunspot values

The results highlight differences in predictive behavior between statistical and neural approaches, particularly in capturing seasonal and long-term trends.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Statsmodels
- TensorFlow / Keras

## Project Structure

- Data preprocessing and exploratory analysis
- Model training and forecasting
- Performance evaluation and visualization

## Notes

- Results may vary depending on random initialization and model hyperparameters.
- The project is intended for experimentation and comparative analysis of forecasting techniques.
