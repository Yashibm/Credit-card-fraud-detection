# Credit card fraud detection

A Feed-Forward Artificial Neural Network (ANN) model to detect fraudulent credit card transactions. The model learns from transaction data (amount, time, transaction features, etc.) to classify whether a transaction is legitimate or fraudulent.

Features:
Input features: transaction time, amount, anonymised transaction variables (V1, V2, …, Vn)
Output: binary classification – fraud (1) or not fraud (0)
ANN trained with backpropagation for optimisation
Handles highly imbalanced dataset using resampling and class weighting
