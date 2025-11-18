# Stock Market Prediction using LSTM

A time series forecasting project that uses Long Short-Term Memory (LSTM) neural networks to predict stock market prices. This implementation focuses on Apple Inc. (AAPL) stock data over a 5-year period.

Kaggle Link: 
https://www.kaggle.com/datasets/iveeaten3223times/massive-yahoo-finance-dataset/data

## Overview

This project demonstrates the application of deep learning techniques for financial time series prediction. It uses a multi-layer LSTM architecture to learn patterns from historical stock prices and forecast future values.

## Features

- **Data Preprocessing**: Automated data cleaning and normalization using MinMaxScaler
- **LSTM Architecture**: Deep neural network with multiple LSTM layers for capturing complex temporal patterns
- **Time Series Cross-Validation**: 10-fold time series split validation to ensure robust model evaluation
- **Comprehensive Metrics**: Multiple evaluation metrics including RMSE, MSE, MAE, R², and explained variance
- **Visualization**: Interactive plots showing actual vs predicted stock prices

## Requirements

```
numpy
pandas
matplotlib
scikit-learn
tensorflow
```

## Installation

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
```

## Dataset

The project expects a CSV file named `stock_details_5_years.csv` with the following structure:
- Company
- Date
- Close (closing price)
- Additional stock features

## Model Architecture

```
Sequential Model:
├── LSTM Layer (200 units, return_sequences=True)
├── LSTM Layer (200 units, return_sequences=True)
├── LSTM Layer (200 units, return_sequences=True)
├── LSTM Layer (200 units)
└── Dense Layer (output)

Optimizer: Adam (learning_rate=0.0001)
Loss: Mean Squared Error
```

## Usage

1. **Prepare your data**: Place your `stock_details_5_years.csv` file in the project directory

2. **Run the notebook**: Execute the cells sequentially to:
   - Load and preprocess data
   - Train the LSTM model
   - Generate predictions
   - Visualize results

3. **Key Parameters**:
   - `n_steps_in = 5`: Number of historical time steps used for prediction
   - `n_steps_out = 1`: Number of future time steps to predict
   - `train_test_split = 0.7/0.3`: 70% training, 30% testing
   - `epochs = 50`: Training epochs per fold

## Model Performance

The model is evaluated using:
- **RMSE** (Root Mean Squared Error)
- **MSE** (Mean Squared Error)
- **MAE** (Mean Absolute Error)
- **R² Score**: Coefficient of determination
- **Explained Variance Score**: Proportion of variance explained by the model

## Results

The trained model produces predictions that are visualized against actual stock prices, allowing for intuitive assessment of model performance. Cross-validation across 10 time-series folds ensures the model generalizes well to unseen data.

## Project Structure

```
.
├── stock_details_5_years.csv    # Input dataset
├── notebook.ipynb               # Main Jupyter notebook
└── README.md                    # Project documentation
```

## Key Insights

- **Sequential Nature**: LSTM networks are particularly well-suited for time series data due to their ability to maintain long-term dependencies
- **Normalization**: MinMaxScaler ensures all features are on the same scale, improving model convergence
- **Time Series Split**: Preserves temporal order during validation, crucial for financial forecasting

## Future Improvements

- [ ] Multi-variate prediction using additional features (Volume, High, Low, Open)
- [ ] Hyperparameter tuning using grid search or Bayesian optimization
- [ ] Implementation of attention mechanisms
- [ ] Comparison with other architectures (GRU, CNN-LSTM hybrid)
- [ ] Real-time prediction pipeline
- [ ] Multiple stock comparison analysis

## License

This project is open source and available for educational purposes.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## Disclaimer

This project is for educational and research purposes only. Stock market prediction is inherently uncertain, and this model should not be used as the sole basis for investment decisions. Always consult with financial professionals before making investment choices.
