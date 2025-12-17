# House Price Prediction with Linear Regression


## Dataset and Target Variable

This project uses a residential housing dataset stored locally in `train.csv` and `test.csv`. The data includes information about individual properties, such as lot size, building type, quality, and various neighborhood and structural attributes.

The target variable is `SalePrice`, which represents the final selling price of each house. The goal of the model is to predict `SalePrice` based on the available features.

## Data Cleaning and Feature Engineering

- Handled missing values by inspecting columns with `NaN` and applying simple strategies such as dropping unusable columns or filling missing entries where appropriate.
- Separated the target variable `SalePrice` from the training features and ensured that the training and test sets shared the same feature columns.
- Encoded or converted any non-numeric features as needed so that the linear regression model could accept all inputs.
- Verified that the final feature matrices for training and testing had consistent shapes and column ordering before fitting the model and making predictions.


## Model Evaluation

A Linear Regression model from scikit-learn was trained on the cleaned training data. The performance of the final model on the test set is summarized using the following metrics:

- R² score on the test set: `R2_TEST_VALUE_HERE`
- Mean Squared Error (MSE) on the test set: `MSE_TEST_VALUE_HERE`

These metrics provide an overall indication of how well the linear regression model explains the variance in house prices and how large the average squared prediction error is.

*Livan Hagi Osman*