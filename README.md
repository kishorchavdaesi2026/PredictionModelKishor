# Diabetes Prediction System

A Machine Learning-based Diabetes Prediction System that uses a Random Forest Classifier to predict whether a person is diabetic or not based on medical parameters.

## 📌 Features

- Load and analyze diabetes dataset
- Data preprocessing and cleaning
- Missing value detection
- Train/Test data splitting
- Random Forest Classifier implementation
- Model accuracy evaluation
- Classification report generation
- Confusion matrix visualization
- Diabetes prediction for new patient data

---

## 🛠️ Technologies Used

- Python 3.9+
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab (Recommended)

---

## 📂 Project Structure

```
Diabetes-Prediction-System/
│
├── diabetes.csv          # Dataset
├── diabetes_prediction.py # Main source code
├── README.md
```

---

## 📋 Dataset Features

The model uses the following input parameters:

| Feature | Description |
|----------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure |
| SkinThickness | Triceps skin fold thickness |
| Insulin | 2-Hour serum insulin |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Diabetes pedigree function |
| Age | Age in years |

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Diabetes-Prediction-System.git
cd Diabetes-Prediction-System
```

### Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib
```

---

## ▶️ Running the Project

### Google Colab

1. Open Google Colab.
2. Create a new notebook.
3. Upload `diabetes.csv`.

```python
from google.colab import files
uploaded = files.upload()
```

4. Copy the project code into the notebook.
5. Click:

```
Runtime → Run All
```

---

### Local Machine

```bash
python diabetes_prediction.py
```

---

## 🔄 System Workflow

```text
Diabetes Dataset
       ↓
Data Preprocessing
       ↓
Feature Selection
       ↓
Train-Test Split
       ↓
Random Forest Classifier
       ↓
Model Training
       ↓
Prediction
       ↓
Diabetic / Not Diabetic
```

---

## 🤖 Machine Learning Model

**Algorithm Used:** Random Forest Classifier

### Output Classes

| Value | Meaning |
|---------|---------|
| 0 | Not Diabetic |
| 1 | Diabetic |

---

## 📊 Expected Output

The program displays:

- Dataset Shape
- Missing Values Report
- Model Accuracy
- Classification Report
- Confusion Matrix
- Diabetes Prediction Result

Example:

```text
Accuracy: 82.50%
```

---

## 🔍 Sample Prediction

```python
sample = [[6,148,72,35,0,33.6,0.627,50]]

prediction = model.predict(sample)

if prediction[0] == 1:
    print("Diabetic")
else:
    print("Not Diabetic")
```

Output:

```text
Diabetic
```

---

## ⚠️ Troubleshooting

### Module Not Found Error

```bash
pip install pandas numpy scikit-learn matplotlib
```

### File Not Found Error

Make sure:

- `diabetes.csv` exists in the project directory.
- The dataset is uploaded correctly in Google Colab.

---

## 📈 Future Enhancements

- Web Application using Flask/Django
- Streamlit Dashboard
- Model Hyperparameter Tuning
- Deployment on Cloud Platforms
- Real-time Prediction API

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Push the branch
5. Create a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

GitHub: https://github.com/yourusername

# ❤️ Heart Disease Prediction System (Project 2)

## 📖 Project Overview

The Heart Disease Prediction System is a Machine Learning project that predicts whether a person is likely to have heart disease based on various medical parameters. The project uses a **Random Forest Classifier** to analyze patient health data and provide accurate predictions.

This project demonstrates the complete machine learning pipeline, including data loading, preprocessing, model training, evaluation, and prediction.

---

# 🎯 Objectives

- Analyze heart disease patient data.
- Perform data preprocessing and cleaning.
- Train a machine learning classification model.
- Evaluate model performance using standard metrics.
- Predict heart disease risk for new patients.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Pandas | Data Manipulation |
| Scikit-Learn | Machine Learning |
| LabelEncoder | Data Encoding |
| Random Forest | Classification Algorithm |
| Google Colab | Development Environment |

---

# 📂 Project Structure

```plaintext
Heart-Disease-Prediction-System/
│
├── heart_disease.csv
├── internship_heart_disease.py.ipynb
├── README.md
│
└── outputs/
    ├── accuracy_report.txt
    └── prediction_results.txt
```

---

# 📊 Dataset Information

The dataset contains patient health information used to predict heart disease.

### Input Features

| Feature | Description |
|----------|-------------|
| age | Age of Patient |
| sex | Gender (Female=0, Male=1) |
| cp | Chest Pain Type |
| trestbps | Resting Blood Pressure |
| chol | Cholesterol Level |
| fbs | Fasting Blood Sugar |
| restecg | Resting ECG Results |
| thalach | Maximum Heart Rate Achieved |
| exang | Exercise-Induced Angina |
| oldpeak | ST Depression |
| slope | Slope of Peak Exercise ST Segment |
| ca | Number of Major Vessels |
| thal | Thalassemia Type |

### Target Variable

| Value | Meaning |
|---------|---------|
| 0 | No Heart Disease |
| 1 | Heart Disease |

---

# ⚙️ System Requirements

### Software Requirements

- Python 3.9 or Higher
- Google Colab (Recommended)
- Jupyter Notebook

### Required Libraries

```bash
pip install pandas scikit-learn
```

---

# 🚀 Installation

## Clone the Repository

```bash
git clone https://github.com/yourusername/Heart-Disease-Prediction-System.git
cd Heart-Disease-Prediction-System
```

## Install Dependencies

```bash
pip install pandas scikit-learn
```

---

# ▶️ Running the Project

## Google Colab

### Step 1: Upload Dataset

```python
from google.colab import files
uploaded = files.upload()
```

Upload:

```plaintext
heart_disease.csv
```

### Step 2: Open Notebook

Open:

```plaintext
internship_heart_disease.py.ipynb
```

### Step 3: Run All Cells

```plaintext
Runtime → Run All
```

---

## Local Machine

```bash
jupyter notebook
```

Open the notebook and execute all cells.

---

# 🔄 Project Workflow

```plaintext
Heart Disease Dataset
          │
          ▼
Data Loading
          │
          ▼
Data Preprocessing
          │
          ▼
Missing Value Check
          │
          ▼
Label Encoding
          │
          ▼
Train-Test Split
          │
          ▼
Random Forest Classifier
          │
          ▼
Model Training
          │
          ▼
Model Evaluation
          │
          ▼
Prediction
          │
          ▼
Heart Disease / No Heart Disease
```

---

# 🤖 Machine Learning Model

### Algorithm Used

**Random Forest Classifier**

### Model Parameters

```python
RandomForestClassifier(
    n_estimators=500,
    max_depth=10,
    random_state=42,
    n_jobs=-1
)
```

### Why Random Forest?

- High Accuracy
- Handles Complex Data Efficiently
- Reduces Overfitting
- Works Well for Classification Tasks
- Robust and Reliable

---

# 📈 Model Evaluation

The model is evaluated using:

- Accuracy Score
- Classification Report
- Precision
- Recall
- F1-Score

### Example Output

```plaintext
Classification Report

Precision    Recall    F1-Score

Accuracy: XX.XX%
```

---

# 🔍 Sample Prediction

### Input

```python
sample = [[
    45,     # age
    0,      # sex
    1,      # cp
    120,    # trestbps
    240,    # chol
    0,      # fbs
    0,      # restecg
    170,    # thalach
    0,      # exang
    1.0,    # oldpeak
    1,      # slope
    0,      # ca
    2       # thal
]]
```

### Prediction

```python
prediction = model.predict(sample)
```

### Output

```plaintext
Heart Disease Detected
```

or

```plaintext
No Heart Disease Detected
```

---

# 📋 Expected Outputs

After successful execution, the system generates:

✅ Dataset Overview

✅ Missing Value Analysis

✅ Encoded Features

✅ Trained Machine Learning Model

✅ Classification Report

✅ Accuracy Score

✅ Heart Disease Prediction

---

# ⚠️ Troubleshooting

## Module Not Found Error

```bash
pip install pandas scikit-learn
```

## Dataset Not Found Error

Ensure:

```plaintext
heart_disease.csv
```

is uploaded correctly and located in the working directory.

---

# 🔮 Future Enhancements

- Streamlit Web Application
- Flask API Deployment
- Real-Time Patient Prediction
- Hyperparameter Optimization
- Advanced Data Visualization
- Cloud Deployment (AWS/Azure/GCP)
- Deep Learning Models

---

# 📚 Learning Outcomes

This project helps in understanding:

- Data Preprocessing
- Feature Engineering
- Label Encoding
- Random Forest Classification
- Model Evaluation Techniques
- Healthcare Data Analytics
- Machine Learning Workflow

---

# 👨‍💻 Author

**Project 2 – Heart Disease Prediction System**

Developed as part of a Machine Learning Project Portfolio.

---

# 📄 License

This project is intended for educational and academic purposes.

**© 2026 All Rights Reserved**

# 🍷 Wine Quality Prediction System (Project 3)

## 📖 Project Overview

The Wine Quality Prediction System is a Machine Learning project designed to predict the quality of wine based on its physicochemical properties. The system analyzes various wine characteristics and uses a machine learning model to classify wine quality accurately.

This project demonstrates the complete machine learning workflow, including data preprocessing, feature analysis, model training, evaluation, and prediction.

---

# 🎯 Objectives

- Analyze wine quality data.
- Perform data preprocessing and cleaning.
- Train a machine learning classification model.
- Evaluate model performance using various metrics.
- Predict wine quality based on input features.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Pandas | Data Analysis |
| NumPy | Numerical Computing |
| Scikit-Learn | Machine Learning |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Development Environment |

---

# 📂 Project Structure

```plaintext
Wine-Quality-Prediction-System/
│
├── winequality.csv
├── internship_winequality.ipynb
├── README.md
│
└── outputs/
    ├── accuracy_report.txt
    ├── confusion_matrix.png
    └── prediction_results.txt
```

---

# 📊 Dataset Information

The dataset contains physicochemical properties of wine samples and their corresponding quality ratings.

### Input Features

| Feature | Description |
|----------|-------------|
| Fixed Acidity | Fixed acidity level |
| Volatile Acidity | Volatile acidity level |
| Citric Acid | Citric acid concentration |
| Residual Sugar | Residual sugar content |
| Chlorides | Chloride concentration |
| Free Sulfur Dioxide | Free sulfur dioxide |
| Total Sulfur Dioxide | Total sulfur dioxide |
| Density | Density of wine |
| pH | Acidity level |
| Sulphates | Sulphate concentration |
| Alcohol | Alcohol percentage |

### Target Variable

| Value | Meaning |
|---------|---------|
| Quality Score | Wine Quality Rating |

---

# ⚙️ System Requirements

### Software Requirements

- Python 3.9 or Higher
- Jupyter Notebook / Google Colab
- Internet Connection

### Required Libraries

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

# 🚀 Installation

## Clone the Repository

```bash
git clone https://github.com/yourusername/Wine-Quality-Prediction-System.git
cd Wine-Quality-Prediction-System
```

## Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

# ▶️ Running the Project

## Google Colab

### Step 1: Upload Dataset

```python
from google.colab import files
uploaded = files.upload()
```

Upload:

```plaintext
winequality.csv
```

### Step 2: Open Notebook

```plaintext
internship_winequality.ipynb
```

### Step 3: Run All Cells

```plaintext
Runtime → Run All
```

---

## Local Machine

### Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```plaintext
internship_winequality.ipynb
```

Run all cells sequentially.

---

# 🔄 Project Workflow

```plaintext
Wine Quality Dataset
          │
          ▼
Data Loading
          │
          ▼
Data Cleaning
          │
          ▼
Exploratory Data Analysis
          │
          ▼
Feature Selection
          │
          ▼
Train-Test Split
          │
          ▼
Machine Learning Model
          │
          ▼
Model Training
          │
          ▼
Model Evaluation
          │
          ▼
Quality Prediction
          │
          ▼
Wine Quality Output
```

---

# 🤖 Machine Learning Model

### Algorithm Used

- Random Forest Classifier / Classification Model
- Supervised Learning Approach

### Why This Model?

- High Prediction Accuracy
- Handles Complex Data Efficiently
- Reduces Overfitting
- Suitable for Classification Tasks
- Works Well on Structured Datasets

---

# 📈 Model Evaluation

The model performance is measured using:

- Accuracy Score
- Classification Report
- Precision
- Recall
- F1-Score
- Confusion Matrix

### Example Output

```plaintext
Dataset Loaded Successfully

Training Model...

Accuracy: XX.XX%

Classification Report Generated
```

---

# 🔍 Sample Prediction

### Input

```python
sample = [[
    7.4,   # Fixed Acidity
    0.70,  # Volatile Acidity
    0.00,  # Citric Acid
    1.9,   # Residual Sugar
    0.076, # Chlorides
    11.0,  # Free Sulfur Dioxide
    34.0,  # Total Sulfur Dioxide
    0.9978,# Density
    3.51,  # pH
    0.56,  # Sulphates
    9.4    # Alcohol
]]
```

### Prediction

```python
prediction = model.predict(sample)
```

### Output

```plaintext
Wine Quality: Good
```

or

```plaintext
Wine Quality: Average
```

---

# 📋 Expected Outputs

After successful execution, the system generates:

✅ Dataset Overview

✅ Data Visualization

✅ Feature Analysis

✅ Trained Machine Learning Model

✅ Accuracy Score

✅ Classification Report

✅ Confusion Matrix

✅ Wine Quality Prediction

---

# 📊 Data Visualization

The project may include visualizations such as:

- Correlation Heatmap
- Feature Distribution Graphs
- Quality Distribution Plot
- Confusion Matrix Visualization

These visualizations help understand feature importance and model performance.

---

# ⚠️ Troubleshooting

## Module Not Found Error

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

## Dataset Not Found Error

Ensure:

```plaintext
winequality.csv
```

is present in the project directory and uploaded correctly.

---

# 🔮 Future Enhancements

- Streamlit Web Application
- Flask API Deployment
- Real-Time Wine Quality Prediction
- Hyperparameter Tuning
- Deep Learning Models
- Cloud Deployment (AWS/Azure/GCP)
- Mobile Application Integration

---

# 📚 Learning Outcomes

This project helps in understanding:

- Data Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Classification Algorithms
- Model Evaluation Techniques
- Data Visualization
- Machine Learning Workflow

---

# 👨‍💻 Author

**Project 3 – Wine Quality Prediction System**

Developed as part of a Machine Learning Project Portfolio.

---

# 📄 License

This project is intended for educational and learning purposes.

**© 2026 All Rights Reserved**

# 🏠 House Price Prediction System (Project 4)

## 📖 Project Overview

The House Price Prediction System is a Machine Learning project designed to estimate the selling price of a house based on various property features such as area, number of bedrooms, bathrooms, stories, parking availability, and other housing characteristics.

This project uses supervised machine learning techniques to analyze housing market data and generate accurate price predictions. It demonstrates the complete machine learning pipeline, from data preprocessing to model deployment-ready predictions.

---

# 🎯 Objectives

- Analyze real estate housing data.
- Perform data preprocessing and feature engineering.
- Train a machine learning regression model.
- Evaluate model performance using regression metrics.
- Predict house prices for new property data.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computation |
| Scikit-Learn | Machine Learning |
| Matplotlib | Data Visualization |
| Seaborn | Data Analysis & Visualization |
| Jupyter Notebook | Development Environment |

---

# 📂 Project Structure

```plaintext
House-Price-Prediction-System/
│
├── Housing.csv
├── internship_house_price.ipynb
├── README.md
│
└── outputs/
    ├── model_accuracy.txt
    ├── prediction_results.txt
    └── visualization_charts/
```

---

# 📊 Dataset Information

The dataset contains various attributes of residential properties used to predict house prices.

### Features Used

| Feature | Description |
|----------|-------------|
| Area | Total area of the house |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Stories | Number of floors |
| Main Road | Accessibility to main road |
| Guest Room | Availability of guest room |
| Basement | Availability of basement |
| Hot Water Heating | Hot water heating facility |
| Air Conditioning | Air conditioning availability |
| Parking | Number of parking spaces |
| Preferred Area | Located in preferred area |
| Furnishing Status | Furnished, Semi-Furnished, or Unfurnished |

### Target Variable

| Variable | Description |
|-----------|-------------|
| Price | Selling price of the house |

---

# ⚙️ System Requirements

## Software Requirements

- Python 3.9 or Higher
- Jupyter Notebook / Google Colab
- Internet Connection

## Hardware Requirements

- Minimum 4 GB RAM
- Dual-Core Processor or Higher

---

# 📦 Required Libraries

Install all required dependencies:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/House-Price-Prediction-System.git
cd House-Price-Prediction-System
```

## Install Dependencies

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

# ▶️ Running the Project

## Using Google Colab

### Step 1: Upload Dataset

```python
from google.colab import files
uploaded = files.upload()
```

Upload:

```plaintext
Housing.csv
```

### Step 2: Open Notebook

```plaintext
internship_house_price.ipynb
```

### Step 3: Run All Cells

```plaintext
Runtime → Run All
```

---

## Using Jupyter Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```plaintext
internship_house_price.ipynb
```

Run all notebook cells sequentially.

---

# 🔄 Project Workflow

```plaintext
Housing Dataset
        │
        ▼
Data Loading
        │
        ▼
Data Cleaning
        │
        ▼
Feature Encoding
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Train-Test Split
        │
        ▼
Regression Model
        │
        ▼
Model Training
        │
        ▼
Model Evaluation
        │
        ▼
House Price Prediction
```

---

# 🤖 Machine Learning Model

### Algorithm Used

**Linear Regression / Regression-Based Model**

### Why Regression?

- Suitable for continuous value prediction.
- Easy to interpret results.
- Efficient for real estate price estimation.
- Provides strong baseline performance.
- Widely used in predictive analytics.

---

# 📈 Model Evaluation Metrics

The model performance is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score (Coefficient of Determination)

### Example Output

```plaintext
Model Training Completed

Mean Absolute Error: XXXX

Mean Squared Error: XXXX

R² Score: 0.87
```

---

# 🔍 Sample Prediction

### Input

```python
sample_house = [[
    7420,  # Area
    4,     # Bedrooms
    2,     # Bathrooms
    3,     # Stories
    1,     # Main Road
    0,     # Guest Room
    1,     # Basement
    0,     # Hot Water Heating
    1,     # Air Conditioning
    2,     # Parking
    1      # Preferred Area
]]
```

### Prediction

```python
predicted_price = model.predict(sample_house)
print(predicted_price)
```

### Output

```plaintext
Predicted House Price:
₹ 8,500,000
```

---

# 📊 Data Visualization

The project includes visualizations such as:

- House Price Distribution
- Correlation Heatmap
- Feature Importance Analysis
- Area vs Price Graph
- Bedrooms vs Price Analysis

These visualizations help understand the factors affecting house prices.

---

# 📋 Expected Outputs

After successful execution, the system generates:

✅ Dataset Summary

✅ Data Cleaning Report

✅ Feature Analysis

✅ Trained Regression Model

✅ Model Performance Metrics

✅ Visualizations

✅ House Price Prediction

---

# ⚠️ Troubleshooting

## Module Not Found Error

Install required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

---

## File Not Found Error

Ensure:

```plaintext
Housing.csv
```

is located in the project directory or uploaded correctly.

---

# 🔮 Future Enhancements

- House Price Prediction Web App
- Streamlit Dashboard
- Flask API Integration
- Real-Time Market Analysis
- Advanced Regression Models
- Hyperparameter Tuning
- Cloud Deployment (AWS/Azure/GCP)
- Deep Learning-Based Price Prediction

---

# 📚 Learning Outcomes

Through this project, you will learn:

- Data Preprocessing
- Feature Encoding
- Exploratory Data Analysis (EDA)
- Regression Algorithms
- Model Evaluation Techniques
- Data Visualization
- Predictive Analytics
- Machine Learning Workflow

---

# 👨‍💻 Author

**Project 4 – House Price Prediction System**

Developed as part of a Machine Learning Internship Portfolio.

---

# 📄 License

This project is intended for educational and academic purposes.

**© 2026 All Rights Reserved**
