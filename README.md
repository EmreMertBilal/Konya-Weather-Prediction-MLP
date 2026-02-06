## 🇬🇧 (EN)

### 1. Project Description
The main objective of this study is to compare the performance of different Machine Learning (ML) algorithms using meteorological data of Konya province between 2002-2023 and to predict monthly average temperatures for the years 2024-2025 using the best performing model. Accurate temperature forecasting is crucial for sectors such as agriculture and energy management.

### 2. Methodology and Data Preprocessing
A 21-year dataset obtained from the General Directorate of Meteorology was utilized. The following preprocessing steps were applied:
* **Normalization:** Data was scaled to the 0-1 range using `MinMaxScaler` to improve Neural Network convergence.
* **Sliding Window Algorithm:** The dataset was transformed for time-series forecasting, where the past 12 months are used to predict the next month.
* **Train/Test Split:** The first 90% of the data was used for training, while the last 24 months (2022-2023) were reserved for testing.

### 3. Models and Hyperparameters
Four different regression models were trained for comparison:

1.  **Linear Regression:** Used as a baseline model for trend analysis.
2.  **SVR (Support Vector Regression):** Configured with RBF kernel, C=100, and Gamma=0.1.
3.  **Random Forest Regressor:** An ensemble method with 100 estimators.
4.  **MLP (Multi-Layer Perceptron):** An Artificial Neural Network with 2 hidden layers (100, 50 neurons) and ReLU activation function.

### 4. Results and Discussion
Model performance was evaluated using R², RMSE, and MAE metrics. The results on the test set are as follows:

| Model | R² Score | MAE (°C) | RMSE |
|-------|----------|----------|------|
| **MLP (ANN)** | **0.937** | **1.82** | **2.18** |
| Random Forest | 0.935 | 1.78 | 2.22 |
| SVR (RBF Kernel) | 0.931 | 1.81 | 2.29 |
| Linear Regression | 0.930 | 1.88 | 2.30 |

The **MLP (Artificial Neural Network)** model was selected as the best model due to having the highest R² score and the lowest RMSE. Consequently, it was used to generate future temperature predictions for 2024 and 2025.

