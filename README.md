# Telecom Customer Churn Prediction

## Overview
This project aims to predict customer churn in the telecom industry using an Artificial Neural Network (ANN). The model is built using TensorFlow/Keras and analyzes various customer attributes to identify those likely to leave the service.

## Dataset
The dataset used in this project contains customer information such as:
- Customer demographics (Gender, Senior Citizen, Partner, Dependents)
- Services signed up for (Phone, Multiple Lines, Internet, etc.)
- Account information (Tenure, Contract, Payment Method, Charges)
- Churn status (Target variable)

## Technologies Used
- Python
- Pandas & NumPy for data manipulation
- TensorFlow/Keras for building the ANN
- Matplotlib/Seaborn for data visualization

## Installation & Usage
1.  **Clone the repository:**
    ```bash
    git clone <your-repo-ur>
    ```
2.  **Install dependencies:**
    Ensure you have the required Python libraries installed. You can install them using pip:
    ```bash
    pip install pandas numpy tensorflow matplotlib seaborn
    ```
3.  **Run the Notebook:**
    Open `telecom_churn_using_ann.ipynb` in Jupyter Notebook or Google Colab to view the analysis and run the model.

## Key Steps
1.  **Data Preprocessing:** Handling missing values, encoding categorical variables, and scaling numerical features.
2.  **Model Building:** Creating a sequential neural network with input, hidden, and output layers.
3.  **Model Training:** compiling and fitting the model to the training data.
4.  **Evaluation:** Measuring model performance using accuracy and other metrics.

## Conclusion
The model predicts customer churn probability, helping the telecom company to take proactive retention measures.
