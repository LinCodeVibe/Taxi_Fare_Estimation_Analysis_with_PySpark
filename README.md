# 🚖 Taxi Fare Estimation Analysis | Big Data ML with Spark MLlib & Decision Trees 
 

## 📌 Objective

This project demonstrates how to build a regression model using **Apache Spark MLlib** to **predict taxi fare amounts** from New York City yellow taxi trip data. Using selected trip features, I trained a **Decision Tree Regressor**, built an ML pipeline, and evaluated the model with **Root Mean Squared Error (RMSE)**.

---

## 📂 Dataset

- **Source:** `2019-04.csv` – NYC Yellow Taxi trip dataset  
- **Selected Columns:**
  - `passenger_count` (4th col)
  - `PULocationID` (8th col)
  - `DOLocationID` (9th col)
  - `total_amount` (17th col — **target**)

---

## 🛠️ Tasks Performed

1. Extracted the 4 required columns from the dataset using PySpark.
2. Split the data into training and testing sets (`trainDF`, `testDF`).
3. Built a **DecisionTreeRegressor** to predict `total_amount`.
4. Created a Spark **Pipeline** with `VectorAssembler` + model.
5. Trained the model on the training dataset.
6. Predicted taxi fare on test data.
7. Evaluated the model using **RMSE** as the performance metric.

---

## ⚙️ Tools & Technologies

- **Apache Spark** (`pyspark`)
- **MLlib** (Machine Learning library in Spark)
- **Jupyter Notebook**
- **Python**

---

## 📊 Output

- ✅ First 10 predictions displayed (features + predicted `total_amount`)
- 📉 **RMSE** value shown in output (e.g., `RMSE = 11.8675`)

---

## ✅ Skills Demonstrated

- Big Data processing using **Spark DataFrames**
- Building Machine Learning models with **Spark MLlib**
- Using **VectorAssembler** for feature engineering
- Regression model training, prediction, and **evaluation**
- **Pipeline** construction and reusable model workflows

---

