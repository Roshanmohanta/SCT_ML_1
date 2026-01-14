# Linear Regression House Price Prediction

This project implements a Linear Regression model from scratch to predict house prices based on square footage, number of bedrooms, and bathrooms.

## Dataset
The dataset used is the Ames Housing dataset (`train.csv`) provided in this project.
The features selected for prediction are:
- `GrLivArea`: Above grade (ground) living area square feet.
- `BedroomAbvGr`: Number of bedrooms above basement level.
- `FullBath`: Full bathrooms above grade.

The target variable is `SalePrice`.

## Project Structure
- `linear_regression.ipynb`: Jupyter Notebook containing the data analysis, model implementation (Gradient Descent), and evaluation.

## Dependencies
- Python 3.x
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

## How to Run
1. Ensure you have the required dependencies installed:
   ```bash
   pip install numpy pandas matplotlib jupyter
   ```
2. Open the notebook:
   ```bash
   jupyter notebook linear_regression.ipynb
   ```
3. Run all cells to train the model and see the results.

## Model Implementation
The linear regression model is implemented using Gradient Descent without relying on high-level machine learning libraries like scikit-learn for the core algorithm. It demonstrates the fundamental mathematics behind linear regression.

## Results
The notebook outputs the Root Mean Squared Error (RMSE) and R-squared score to evaluate the model's accuracy. It also includes visualization of the cost convergence and predicted vs. actual prices.
