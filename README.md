# California Housing Price Prediction – Linear Regression

## Project Overview
This project applies a **Linear Regression** model to predict median house prices using the **California Housing dataset** provided by `scikit-learn`. It demonstrates a complete machine learning workflow from data loading to model evaluation and visualization.

## Steps Performed
1. Loaded the California Housing dataset and converted it into a Pandas DataFrame  
2. Performed basic data inspection using `.head()`, `.info()`, and `.describe()`  
3. Separated input features (X) and target variable (y)  
4. Split the dataset into training and testing sets using a fixed random state  
5. Trained a Linear Regression model on the training data  
6. Predicted house prices on the test dataset  
7. Evaluated the model using **MAE** and **RMSE**  
8. Created a **Predicted vs Actual** scatter plot to visualize performance  
9. Interpreted model coefficients to identify important features  

## Files Included
- `California_Housing_Linear_Regression.ipynb` – Final Jupyter Notebook  
- `Predicted_vs_Actual.png` – Predicted vs Actual scatter plot  
- `MAE_RMSE_Report.txt` – Model evaluation metrics  
- `README.md` – Project documentation  

## Evaluation Metrics
- **MAE (Mean Absolute Error):** Average absolute prediction error  
- **RMSE (Root Mean Squared Error):** Penalizes larger prediction errors  

## Conclusion
The Linear Regression model captures general trends in California house prices. Evaluation metrics and visualization show reasonable performance, with potential for improvement using more advanced regression techniques.

## Author
**Inzamam Mohd**
