# Fraud Risk Detection Dashboard

## Overview
This project implements a comprehensive fraud detection system for credit card transactions by combining **rule-based analysis** and **machine learning**. It processes transaction data, extracts meaningful features, applies a hybrid fraud scoring mechanism, and generates an executive PDF dashboard with key metrics and visualizations.

## Features
- Time, amount, behavioral, and PCA-based feature engineering  
- Rule-based scoring using domain knowledge and statistical thresholds  
- Random Forest machine learning model for predictive fraud detection  
- Hybrid scoring combining rule-based and ML outputs  
- PDF dashboard generation with detailed metrics and charts  

## Dataset
The project uses the [Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) from Kaggle.  
*Note:* The dataset is not included due to size and licensing but can be downloaded freely from Kaggle.

## Installation

1. Clone the repository:  
```bash
git clone https://github.com/yourusername/fraud-detection-dashboard.git

2. Navigate to the project folder:

cd fraud-detection-dashboard

3. Install dependencies:

pip install -r requirements.txt

4. Place the dataset CSV (creditcard.csv) in the project folder.

Usage

Run the Jupyter Notebook Fraud_Detection_Dashboard.ipynb or the Python script to:

Load and preprocess data

Perform feature engineering

Train the ML model and calculate hybrid fraud scores

Generate a detailed PDF fraud detection report

Example (if using script):

python fraud_detection.py

File Structure
fraud-detection-dashboard/
│
├── creditcard.csv              # Dataset (user-provided)
├── Fraud_Detection_Dashboard.ipynb  # Main notebook
├── fraud_detection.py          # Optional Python script
├── reports/                    # Generated PDF reports
├── requirements.txt            # Python dependencies
└── README.md                   # Project documentation

Results

The project outputs include:

Rule-based fraud detection statistics

ML model evaluation metrics

Hybrid fraud scoring combining rules and AI

Visualizations such as pie charts, feature importance, and fraud distribution by hour and amount

Technologies Used

Python 3.x

Pandas, NumPy

Matplotlib

Scikit-learn

Jupyter Notebook

Contributing

Contributions and suggestions are welcome! Please open an issue or submit a pull request.

License

This project is licensed under the MIT License.

Contact

Author: Hetali Shah
LinkedIn: https://www.linkedin.com/in/hetali-shah-a1a184324

Email: hetalishah1401@gmail.com
 