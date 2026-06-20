# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview

This project focuses on predicting house prices using machine learning techniques. The goal is to analyze different property features and build models that can estimate house prices accurately.

## 🎯 Objective

- Explore and preprocess the housing dataset.
- Identify the factors that influence house prices.
- Build and compare machine learning models.
- Evaluate model performance using standard metrics.
- Visualize important patterns and relationships in the data.

## 📂 Dataset

The dataset contains **545 house records** with features such as:
- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road Access
- Guest Room
- Basement
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status
- House Price (Target Variable)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🤖 Machine Learning Models

The following models were implemented:

1. Linear Regression
2. Random Forest Regression

## 📊 Model Performance

### Linear Regression
- MAE: 970,043
- RMSE: 1,324,507
- R² Score: 0.653

### Random Forest Regression
- MAE: 1,022,560
- RMSE: 1,401,497
- R² Score: 0.611

Linear Regression performed better for this dataset.

## 📈 Visualizations

The project includes:
- House Price Distribution
- Correlation Heatmap
- Actual vs Predicted House Prices

## 🔍 Key Findings

- House area has the strongest impact on price.
- Bathrooms, air conditioning, stories, parking, and bedrooms also influence house prices.
- Most houses fall within the low to medium price range.
- Linear Regression outperformed Random Forest for this dataset.

## 💡 Conclusion

The project demonstrates that machine learning can be effectively used for house price prediction. The findings suggest that larger houses with better amenities and preferred locations generally have higher market values.

## 📁 Project Files

```
analysis.ipynb
Housing.csv
Summary.pdf
Charts/
README.md
```

## 👩‍💻 Author

**Chirra Nandhini Reddy**

B.Tech – Computer Science and Engineering (Data Science)

Hyderabad Institute of Technology and Management

---

*This project was completed as part of an internship task.*
