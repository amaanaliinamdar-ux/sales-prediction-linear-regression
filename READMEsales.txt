# Sales Prediction Using Linear Regression

## What’s This Project About?  
This project is all about predicting product sales based on how much money is spent on advertising across TV, Radio, and Newspaper. The goal? To see which advertising channels really move the needle when it comes to sales.


## The Data  
The dataset comes from Kaggle and includes:  
- **TV**: Advertising budget for TV  
- **Radio**: Advertising budget for Radio  
- **Newspaper**: Advertising budget for Newspaper  
- **Sales**: How many products were sold


## How I Approached It  
- I split the data into training and test sets to make sure the model learns and gets tested properly.  
- Used a simple Linear Regression model to find the relationship between ad spend and sales.  
- Evaluated the model using error metrics like MSE, RMSE, and MAE to see how well it’s doing.


## What I Found  
- TV and Radio ads have a clear positive impact on sales.  
- Newspaper ads seem to have less influence.  
- The linear regression model fits the data pretty well — it’s stable and gives reliable predictions.  
- I didn’t use any complex techniques or regularization because the simple model was already doing a great job.


