# LSTM-Based Time-Series Forecasting

This notebook contains a class experiment on LSTM-based time-series forecasting using the UCI Appliances Energy Prediction Dataset.

## Objective

To use an LSTM neural network to predict household appliance energy consumption based on previous time steps.

## Experiment Includes

- Loading and preprocessing the dataset
- Converting the date column to datetime
- Selecting `Appliances` as the target variable
- Normalizing data using MinMaxScaler
- Creating sequences using the previous 10 time steps
- Chronological 80:20 train-test split
- Building and training an LSTM model
- Calculating MAE, MSE, RMSE and R²
- Plotting training loss
- Comparing actual and predicted values

## Model

- LSTM: 50 units
- Dense: 25 neurons
- Output: 1 neuron
- Optimizer: Adam
- Loss: Mean Squared Error (MSE)

## Dataset

UCI Appliances Energy Prediction Dataset
