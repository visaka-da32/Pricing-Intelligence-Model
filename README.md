3-Step Pricing Intelligence Pipeline

This project is broken into three separate, sequential scripts. You must run them in order:

python step_1_segmentation.py

python step_2_demand_prediction.py

python step_3_optimization.py

Step 1: step_1_segmentation.py

What it does: Generates all the mock customer and sales data, performs K-Means clustering to segment the customers, and prints the cluster analysis.

Output:

customer_data_segmented.csv: The full customer list with their new cluster ID.

sales_data.csv: The full sales transaction history.

Step 2: step_2_demand_prediction.py

What it does: Loads the two CSV files from Step 1. It then trains a separate XGBoost demand prediction model for each customer cluster.

Output:

demand_models.joblib: A single file containing the dictionary of trained models (one for each cluster).

model_features.joblib: A file containing the list of feature names, which is needed for prediction in the next step.

Step 3: step_3_optimization.py

What it does: Loads the .joblib model files from Step 2 and the customer_data_segmented.csv from Step 1. It then runs the find_optimal_price simulation for two different customer types to show how the personalized pricing works.

Output:

Prints the final profit-maximizing price for a "Bargain Hunter" and a "Loyal Customer" to the console.