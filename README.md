# Real-Time Financial Fraud Detection Using Graph AI

A machine learning-based financial fraud detection system that analyzes transaction patterns and account relationships to identify potentially fraudulent transactions.

## Project Overview

Financial fraud detection is an important challenge in digital payment systems. This project explores how machine learning and graph-based network analysis can help identify suspicious financial transactions.

The system uses a Random Forest classifier to predict transaction fraud probability and NetworkX to analyze sender-receiver relationships in a transaction network.

## Key Features

- **Fraud Prediction:** Predicts whether a transaction is potentially fraudulent or legitimate.
- **Transaction Risk Assessment:** Displays fraud probability using a configurable detection threshold.
- **Data Analytics:** Visualizes fraud distribution, transaction amounts, transaction types and feature correlations.
- **Graph-Based Analysis:** Represents sender and receiver accounts as nodes and transactions as edges.
- **PageRank Analysis:** Identifies influential accounts in the sampled transaction network.
- **Feature Importance:** Displays the features contributing to the Random Forest model.
- **Interactive Dashboard:** Provides a Gradio interface for prediction, analytics, graph analysis and simulation.

## Technologies Used

- Python
- Pandas and NumPy
- Scikit-learn
- NetworkX
- Plotly
- Gradio
- Matplotlib

## Machine Learning Approach

The project uses a Random Forest classifier for binary fraud classification.

Selected input features:
- Transaction amount
- Original sender balance
- New sender balance
- Original receiver balance
- New receiver balance
- Transaction type

The implementation samples up to 50,000 records and creates a training subset with a 3:1 legitimate-to-fraud transaction ratio.

The model uses 50 decision trees, a maximum depth of 10 and balanced class weights.

## Dashboard Modules

1. **Fraud Prediction:** Enter transaction details and obtain a fraud probability and prediction.
2. **Data Analytics:** Explore transaction distributions, fraud ratios and correlations.
3. **Graph Network:** Analyze sampled sender-receiver relationships and PageRank scores.
4. **Model Insights:** Understand feature importance.
5. **Simulation Lab:** Demonstrate a simulated stream of transaction risk probabilities.

## Dataset

The project uses the PaySim financial transaction dataset.

Dataset file:
`PS_20174392719_1491204439457_log.csv`

The dataset should be downloaded separately and placed in the location expected by the notebook.

## How to Run

1. Clone this repository.
2. Install the required Python libraries.
3. Download the dataset and configure its path in the notebook.
4. Open the notebook in Google Colab or Jupyter Notebook.
5. Run the cells sequentially.
6. Launch the Gradio dashboard.

Install dependencies:

```bash
pip install pandas numpy scikit-learn networkx plotly gradio matplotlib
```

## Project Limitations

- The project uses a sampled dataset rather than a live banking transaction feed.
- The graph analysis is performed on sampled transaction relationships.
- The simulation module generates random probabilities for demonstration; it is not a live transaction stream.
- Predictions are model estimates and should not be treated as guaranteed fraud determinations.

## Future Enhancements

- Improve graph visualization and network-based fraud analysis.
- Explore advanced graph machine learning techniques.
- Integrate real-time transaction data streams.
- Improve model evaluation using precision, recall, F1-score and PR-AUC.

## Author

**Aditi Sinha**

MCA | Data Science & Machine Learning Enthusiast
