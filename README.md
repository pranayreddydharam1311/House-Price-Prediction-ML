# 🏠 House Price Prediction Using Machine Learning

## 📌 Project Overview

This project develops an end-to-end Machine Learning application to predict house prices based on different property features using Linear Regression.

The application analyzes housing data, trains a Machine Learning model, evaluates its performance, and provides an interactive web interface using Streamlit.

## 🎯 Project Objectives

- Load and explore housing datasets.
- Clean and preprocess housing data.
- Identify important features affecting house prices.
- Train a Linear Regression model.
- Evaluate model performance.
- Save and load the trained model.
- Develop an interactive Streamlit application.
- Predict house prices using user inputs.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Google Colab
- GitHub

## 📊 Dataset Information

**Dataset:** California Housing Dataset

The dataset contains 20,640 records and 8 input features.

### Input Features

| Feature | Description |
|---|---|
| MedInc | Median Income |
| HouseAge | Average House Age |
| AveRooms | Average Number of Rooms |
| AveBedrms | Average Number of Bedrooms |
| Population | Population |
| AveOccup | Average Occupancy |
| Latitude | Geographic Latitude |
| Longitude | Geographic Longitude |

**Target Variable:** MedHouseVal (Median House Value)

## ⚙️ Project Workflow

1. Import required Python libraries.
2. Load the California Housing Dataset.
3. Perform data cleaning.
4. Explore and visualize the dataset.
5. Identify important features.
6. Split the dataset into training and testing sets.
7. Train the Linear Regression model.
8. Evaluate the model using MAE, MSE, RMSE and R² Score.
9. Save the trained model using Joblib.
10. Build a Streamlit web application.
11. Deploy the application.

## 📁 Project Structure

```text
House-Price-Prediction-ML/
│
├── Housing_Data_Analysis.ipynb
├── House_Price_Model_Training.ipynb
├── House_Price_Prediction_App.py
├── trained_housing_model.pkl
├── requirements.txt
└── README.md
```

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/House-Price-Prediction-ML.git
```

### Step 2: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 3: Run the Streamlit Application

```bash
streamlit run House_Price_Prediction_App.py
```

### Step 4: Predict House Prices

- Enter the property details.
- Click the Predict House Price button.
- View the estimated house price.

## 📈 Model Evaluation

The Linear Regression model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

The evaluation results are generated during model training.

## 🌐 Project Links

- **GitHub Repository:** D Pranay reddy
