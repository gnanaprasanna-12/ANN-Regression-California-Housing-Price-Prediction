# ANN-Regression-California-Housing-Price-Prediction

## Project Overview
This project uses an Artificial Neural Network (ANN) Regression model to predict California house prices based on various housing features. The model is developed using TensorFlow and Keras.

## Objective
To build and train an ANN Regression model that predicts continuous numerical values (house prices) using housing-related input features.

## Dataset Description
- **Dataset:** California Housing Dataset
- **Total Records:** 20,640
- **Input Features:** 8
- **Target Variable:** `MedHouseVal`

### Features
- MedInc – Median Income
- HouseAge – House Age
- AveRooms – Average Rooms
- AveBedrms – Average Bedrooms
- Population – Population
- AveOccup – Average Occupancy
- Latitude – Latitude
- Longitude – Longitude

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## Project Workflow
1. Business Problem Understanding
2. Dataset Loading
3. Exploratory Data Analysis (EDA)
4. Missing Values and Duplicate Handling
5. Feature and Target Separation
6. Train, Validation, and Test Split
7. Feature Scaling using StandardScaler
8. ANN Model Building
9. Model Compilation using Adam Optimizer and MSE Loss
10. Model Training
11. Applying EarlyStopping and ModelCheckpoint Callbacks
12. Model Evaluation
13. Actual vs. Predicted Visualization

## ANN Model Architecture
The ANN model consists of the following layers:

| Layer | Configuration |
|---|---|
| Input Layer | 8 Input Features |
| Hidden Layer 1 | 64 Neurons, Tanh Activation |
| Dropout Layer 1 | 0.2 |
| Hidden Layer 2 | 32 Neurons, Tanh Activation |
| Dropout Layer 2 | 0.1 |
| Output Layer | 1 Neuron, Linear Activation |

## Model Evaluation Metrics
The model performance is evaluated using:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Measures how well the model explains variations in house prices.

## Visualizations
- Target Variable Distribution
- Training and Validation Loss Graph
- Actual vs. Predicted House Prices

## Conclusion
An Artificial Neural Network Regression model was developed to predict California house prices. The project covers the complete machine learning workflow, including data preprocessing, feature scaling, ANN architecture design, model training, and performance evaluation.

This project helped demonstrate the application of deep learning techniques to real-world regression problems.

## Project Files
- `ANN_Regression.ipynb` – Complete project implementation.
- `README.md` – Project documentation.
- `housing.csv` – Dataset file (if downloaded and used locally).

---

**Project Type:** Machine Learning – ANN Regression  
**Dataset:** California Housing Dataset  
**Framework:** TensorFlow / Keras  
**Language:** Python
