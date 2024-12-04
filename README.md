Graduate Machine Learning - CS 7641
Project: Uber Fare Price Prediction

Team: Ari Nair, Leo Alexeyev, Suhas Kumar, Sanjay Vijayasekar, Adil Shaik

TA: Liam Pilarski

uber.csv file is our raw unprocessed data that we are using. 

linear_regression_final2.ipynb is the Jupyter Notebook that contains all data preprocessing methods implemented (data cleaning, data transformation, and feature engineering), as well as our first model, which is a linear regression model aiming to predict the fare of an Uber ride. Additionally, we use visualizaitons to better understand our data and how well our model is performing. We also display the results using metrics such as R^2, MAE, and RMSE.

random_forest.ipynb is the Jupyter Notebook that contains data preprocessing methods (data cleaning, data transformation, and feature engineering) and the implementation for a random forest model which predicts the fare of an Uber ride. We evaluate our results using R^2, MAE, and RMSE metrics, as well as visualizations which show actual vs. predicted fares, a residual histogram, a feature importance plot, and a learning curve visualization.

gmm.ipynb is the Jupyter Notebook that contains all the data preprocessing methods implemented thus far (data cleaning, data transformation, and feature engineering) and implements a Gaussian Mixture Model, an unsupervised model to attempt to predict fare prices. We apply a 2D variation by combining the passenger count and distance in various methods (summation, weighted summation, multiplication). We also apply a 3D variation using fare prices on the z-axis and choose passenger count as well as distance as the x and y to use as input. We displayed visualizations of the results as well as calculated RSME to evaluate our results.
