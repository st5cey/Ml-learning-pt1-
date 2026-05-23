**My First Machine Learning Model: House Price Predictor
**

This was the very first step in my journey into Artificial Intelligence and Data Science. It is a simple Linear Regression model that predicts house prices based on their square footage.

**The Goal
**

To understand how a machine learning model "learns" a mathematical relationship between two numbers: Square Feet (the input) and Price (the output).

**The Data
**

I created a small dataset of 5 houses:
1,000 sq ft = $200,000
1,500 sq ft = $300,000
2,000 sq ft = $400,000
2,500 sq ft = $500,000
3,000 sq ft = $600,000

**How it Works
**

_Visualization_: I used matplotlib to create a scatter plot to see the relationship (it's a perfectly straight line!).
_Training_: I used Scikit-Learn's LinearRegression model.
The "Fit": The model analyzed the 5 houses and realized that for every 1 square foot, the price goes up by $200.
_Prediction_: I tested the model by asking it to predict the price of a 1,800 sq ft house.

**The Result
**

The model predicted a price of $360,000.00, which is exactly right based on the pattern!

**Tools Used
**

Python
Pandas (for the data table)
Matplotlib (for the graph)
Scikit-Learn (for the Linear Regression model)
