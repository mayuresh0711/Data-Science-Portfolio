# 📊 Data Science & Machine Learning Portfolio

A comprehensive collection of hands-on data science assignments covering fundamental to advanced topics in Python, Statistics, Machine Learning, Deep Learning, and NLP. This portfolio demonstrates practical expertise in building predictive models, analyzing data, and deriving insights from real-world datasets.

**Institution:** ExcelR - Institute of Business Analytics, Bangalore  
**Duration:** Complete Data Science Curriculum

---

## 🎯 Portfolio Overview

This repository contains 20+ assignments showcasing end-to-end data science projects with well-commented code, visualizations, and detailed analysis. Each assignment includes data exploration, preprocessing, modeling, evaluation, and insights.

### Skills Demonstrated
- **Python Programming** | Data Manipulation & Analysis
- **Statistical Analysis** | Hypothesis Testing & A/B Testing
- **Exploratory Data Analysis (EDA)** | Data Visualization
- **Machine Learning** | Supervised & Unsupervised Learning
- **Deep Learning** | Neural Networks, RNN, NLP
- **Time Series Analysis** | Forecasting & ARIMA Models
- **Model Evaluation** | Cross-validation, Hyperparameter Tuning

---

## 📚 Assignment Breakdown

### **Foundation & Python Basics**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 1 | [Basics of Python](Assignment_1_Basics_of_python.ipynb) | Variables, Data Types, Loops, Functions | Core Python concepts and syntax |
| 2 | [Data Structures, Functions, NumPy & Pandas](Assignment_2_Data_Structures_Functions_Numpy_%26_Pandas.ipynb) | Lists, Dictionaries, NumPy, DataFrames | Data manipulation and array operations |

### **Statistics & Hypothesis Testing**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 3 | [Basic Statistics - Part 1](Assignment_3_Basic_statistics_1.ipynb) | Descriptive Statistics, Distributions | Mean, Median, Mode, Variance, Standard Deviation |
| 4 | [Basic Statistics - Part 2](Assignment_4_BASIC%20STATISTICS-2.ipynb) | Probability, Distributions, Confidence Intervals | Normal Distribution, Z-scores, Confidence Intervals |
| 6 | [Hypothesis Testing](Assignment_6_Hypothesis_Testing.ipynb) | t-tests, ANOVA, Chi-square | Statistical significance testing |

### **Exploratory Data Analysis (EDA)**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 5 | [EDA - Part 1](Assignment_5_EDA_1.ipynb) | Data Cleaning, Visualization, Outliers | Understanding data distributions and patterns |
| 9 | [Data Preprocessing](Assignment_9_Data_Preprocessing.ipynb) | Missing Values, Scaling, Encoding | Data preparation for modeling |

### **Regression Analysis**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 7 | [Multiple Linear Regression (MLR)](Assignment_7_MLR.ipynb) | Multiple Predictors, Model Evaluation | R², RMSE, Feature Importance |
| 8.1 | [Logistic Regression](Assignment_8.1_Logistic_Regression.ipynb) | Binary Classification, Probability Estimation | Sigmoid function, Decision Boundaries |
| 8.2 | [Logistic Regression Model Deployment](Assignment_8.2_Logistic_Model_Dep.ipynb) | Model Persistence, Predictions | Real-world deployment scenarios |

### **Classification & Tree-Based Models**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 10 | [Support Vector Machine (SVM)](Assignment_10_SVM.ipynb) | Kernel Methods, Hyperplane Optimization | Non-linear classification, kernel tricks |
| 11 | [Decision Tree](Assignment_11_Decision_Tree.ipynb) | Tree Construction, Pruning, Gini/Entropy | Interpretability, feature importance |
| 12 | [Random Forest](Assignment_12_Random_Forest.ipynb) | Ensemble Methods, Bagging | Reduced overfitting, improved generalization |
| 13 | [LGBM & XGBM](Assignment_13_LGBM_%26_XGBM.ipynb) | Gradient Boosting, Hyperparameter Tuning | State-of-the-art ensemble techniques |

### **Dimensionality Reduction**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 14 | [Principal Component Analysis (PCA)](Assignment_14_PCA.ipynb) | Feature Reduction, Variance Explained | Curse of dimensionality, visualization |

### **Unsupervised Learning**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 15 | [Clustering Analysis](Assignment_15_Clustering_Analysis.ipynb) | K-means, Hierarchical Clustering, DBSCAN | Customer Segmentation, Silhouette Score |

### **Recommendation Systems**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 16 | [Recommendation System](Assignment_16_Recommendation_System.ipynb) | Collaborative Filtering, Content-based | Personalized recommendations |

### **Time Series Analysis**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 17 | [Time Series Forecasting - Exchange Rates](Assignment_17_Timeseries.ipynb) | ARIMA, Exponential Smoothing, Holt's Method | **[See detailed project below](#-assignment-17-exchange-rate-forecasting)** |

### **Deep Learning**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 18 | [Neural Networks](Assignment_18_Neural_Networks.ipynb) | Perceptron, MLP, Activation Functions | Backpropagation, gradient descent |
| 20 | [Recurrent Neural Networks (RNN)](Assignment_20_RNN.ipynb) | LSTM, GRU, Sequential Data | Time-dependent learning, sequence modeling |

### **Natural Language Processing**

| # | Assignment | Topics | Key Learnings |
|---|-----------|--------|---------------|
| 19 | [NLP - Natural Language Processing](Assignment_19_NLP.ipynb) | Text Preprocessing, Tokenization, Sentiment Analysis | Word embeddings, text classification |

---

## 🔥 Featured Project: Exchange Rate Forecasting (Assignment 17)

### **Project Overview**
Comprehensive time series analysis to forecast USD-AUD exchange rates using ARIMA and Exponential Smoothing techniques.

### **Datasets Used**
- `exchange_rate.csv` - Daily exchange rate data from 1990 onwards

### **Key Techniques**
- ✅ **Stationarity Testing** - Augmented Dickey-Fuller (ADF) test
- ✅ **ACF/PACF Analysis** - Parameter selection for ARIMA
- ✅ **ARIMA Modeling** - AutoRegressive Integrated Moving Average (3,1,3)
- ✅ **Exponential Smoothing** - Simple Exponential Smoothing (SES)
- ✅ **Holt's Linear Trend** - Trend-capturing forecasting
- ✅ **Model Diagnostics** - Ljung-Box and Jarque-Bera tests
- ✅ **Error Metrics** - MAE, RMSE, MAPE comparison

### **Results**
| Model | MAE | RMSE | MAPE |
|-------|-----|------|------|
| SES | 0.1776 | 0.2054 | 22.79% |
| **Holt's Linear Trend** | **0.1298** | **0.1499** | **16.63%** |

**Conclusion:** Holt's Linear Trend method outperformed SES by capturing the trend component in exchange rate movements.

---

## 📊 Datasets

All datasets are included in the `csv_files/` directory:

```
csv_files/
├── adult_with_headers.csv          # Classification dataset
├── amazonreviews.tsv               # NLP/Sentiment analysis
├── anime.csv                       # Recommendation systems
├── Billing_Data.csv                # EDA & preprocessing
├── Cardiotocographic.csv           # Classification task
├── diabetes.csv                    # Regression/Classification
├── exchange_rate.csv               # Time series forecasting
├── monthly_milk_production.csv     # Time series analysis
├── Patient_Data.csv                # Healthcare analytics
├── Pharma_Industry.csv             # Business analytics
├── sales_data_with_discounts.csv   # Sales forecasting
├── sonardataset.csv                # SVM classification
├── ToyotaCorolla - MLR.csv         # Linear regression
└── wine.csv                        # Multi-class classification
```

---

## 🛠️ Tech Stack

### Programming & Data Manipulation
- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning library

### Statistical Analysis & Visualization
- **SciPy** - Statistical computations
- **Matplotlib** - Static visualizations
- **Seaborn** - Statistical graphics
- **Plotly** - Interactive visualizations

### Time Series & Advanced Models
- **Statsmodels** - Time series analysis (ARIMA, Exponential Smoothing)
- **TensorFlow/Keras** - Deep learning

### Model Evaluation
- **Cross-validation** - K-fold, stratified split
- **Hyperparameter tuning** - GridSearchCV, RandomSearchCV
- **Metrics** - Accuracy, Precision, Recall, F1, ROC-AUC, MAE, RMSE, MAPE

---

## 🚀 Getting Started

### Prerequisites
```bash
python >= 3.7
pip install pandas numpy scikit-learn matplotlib seaborn plotly
pip install scipy statsmodels tensorflow keras
```

### Installation
```bash
# Clone the repository
git clone https://github.com/mayuresh0711/Data-Science-Portfolio.git
cd Data-Science-Portfolio

# Install dependencies
pip install -r requirements.txt
```

### Running Notebooks
```bash
# Start Jupyter
jupyter notebook

# Open any assignment notebook to explore
```

---

## 📈 Learning Path

### Beginner → Intermediate → Advanced

```
Foundation
├── Python Basics & Data Structures
├── NumPy & Pandas
└── Data Visualization

Statistics & EDA
├── Descriptive Statistics
├── Hypothesis Testing
└── Exploratory Data Analysis

Supervised Learning
├── Linear Regression
├── Logistic Regression
├── Tree-based Models (Decision Tree, Random Forest)
└── Ensemble Methods (XGBM, LGBM)

Unsupervised Learning
├── Clustering (K-means, Hierarchical)
└── Dimensionality Reduction (PCA)

Advanced Topics
├── Time Series Analysis & Forecasting
├── Deep Learning (Neural Networks, RNN)
├── Natural Language Processing
└── Recommendation Systems
```

---

## 💡 Key Takeaways

### Data Preparation
- Handling missing values and outliers
- Feature scaling and normalization
- Categorical encoding (One-hot, Label Encoding)
- Train-test split and cross-validation

### Model Development
- Hyperparameter tuning and grid search
- Cross-validation for robust evaluation
- Ensemble methods for improved performance
- Regularization techniques (L1/L2)

### Model Evaluation
- Classification metrics: Accuracy, Precision, Recall, F1, ROC-AUC
- Regression metrics: MAE, RMSE, MAPE, R²
- Residual analysis for diagnostics
- Feature importance and interpretability

### Best Practices
- Well-commented, readable code
- Exploratory data analysis before modeling
- Multiple model comparison
- Performance visualization and reporting

---

## 📂 Project Structure

```
Assignment-Data-Science-and-Gen-AI-Excelr-Institute-of-Banglore--main/
├── Assignment_1_Basics_of_python.ipynb
├── Assignment_2_Data_Structures_Functions_Numpy_&_Pandas.ipynb
├── ... (Assignments 3-20)
├── Assignment_17_Timeseries.ipynb
├── Assignment_20_RNN.ipynb
├── csv_files/
│   ├── exchange_rate.csv
│   ├── diabetes.csv
│   ├── wine.csv
│   └── ... (12+ datasets)
├── README.md
└── requirements.txt
```

---

## 📊 Assignment Statistics

| Category | Count | Topics |
|----------|-------|--------|
| Foundation | 2 | Python, Data Structures, NumPy, Pandas |
| Statistics | 3 | Descriptive Stats, Hypothesis Testing |
| Supervised Learning | 8 | Regression, Classification, Ensembles |
| Unsupervised Learning | 2 | Clustering, Dimensionality Reduction |
| Advanced Topics | 5 | Time Series, Deep Learning, NLP |
| **Total** | **20+** | Comprehensive Data Science Curriculum |

---

## 🎓 Learning Outcomes

After completing this portfolio, you will be able to:

✅ Perform end-to-end data analysis and preprocessing  
✅ Build and evaluate supervised learning models  
✅ Implement unsupervised learning techniques  
✅ Conduct hypothesis testing and statistical analysis  
✅ Forecast time series data using ARIMA and Exponential Smoothing  
✅ Build neural networks and deep learning models  
✅ Apply NLP techniques for text analysis  
✅ Create recommendation systems  
✅ Optimize models through hyperparameter tuning  
✅ Interpret and communicate findings effectively  

---

## 🔗 Quick Links

- 📚 **Course Institution:** [ExcelR - Institute of Business Analytics](https://www.excelr.com/)
- 🐍 **Python Documentation:** [python.org](https://www.python.org/)
- 📊 **Pandas Documentation:** [pandas.pydata.org](https://pandas.pydata.org/)
- 🤖 **Scikit-Learn Guide:** [scikit-learn.org](https://scikit-learn.org/)
- 🧠 **TensorFlow/Keras:** [tensorflow.org](https://www.tensorflow.org/)

---

## 💼 How to Use This Portfolio

### For Learning
- Work through assignments sequentially
- Modify code and experiment with parameters
- Complete the exercises and challenges
- Build upon existing projects

### For Job Interviews
- Discuss specific projects and methodologies
- Highlight model selection and evaluation criteria
- Explain hyperparameter tuning decisions
- Demonstrate problem-solving approach

### For Portfolio Presentation
- Reference completed assignments
- Showcase visualizations and results
- Explain key insights and findings
- Discuss lessons learned

---

## 📝 Assignment Highlights

### 🏆 Most Impactful Projects

1. **Time Series Forecasting** - Real-world application in financial forecasting
2. **Recommendation System** - Collaborative filtering implementation
3. **XGBM & LGBM** - State-of-the-art ensemble techniques
4. **Neural Networks** - Deep learning fundamentals
5. **NLP** - Text analysis and sentiment classification

---

## 🚀 Next Steps & Advanced Topics

- **Feature Engineering** - Domain-specific feature creation
- **Model Deployment** - Flask/FastAPI for production
- **MLOps** - Model versioning and monitoring
- **Advanced NLP** - Transformers, BERT, GPT
- **Reinforcement Learning** - Agents and decision-making
- **Computer Vision** - Image classification and detection

---

## 📬 Contact & Feedback

Feel free to explore the assignments, contribute improvements, or reach out with questions!

- **GitHub:** [View Profile](https://github.com/mayuresh0711)
- **LinkedIn:** [Connect Here](https://www.linkedin.com/in/mayuresh-ahire-ab079b2a3/)
- **Email:** ahiremayuresh4@gmail.com

---

## 📄 License

This portfolio is part of the ExcelR Data Science curriculum. All code and materials are provided for educational purposes.

---

## 🙏 Acknowledgments

- **ExcelR Institute** - Comprehensive curriculum design
- **Open Source Community** - Scikit-learn, TensorFlow, Statsmodels
- **Mentors & Instructors** - Guidance throughout the program

---

## 📮 Citation

If you reference this portfolio in your work, please cite:

```
Author: Mayuresh Ahire
Portfolio: Data Science & Machine Learning Assignments
Institution: ExcelR - Institute of Business Analytics, Bangalore
Year: 2026
```

---

**Last Updated:** March 2026  
**Status:** ✅ Active & Maintained

---

<div align="center">

### ⭐ If you find this portfolio helpful, please consider giving it a star!

**[View Profile](https://github.com/mayuresh0711) | [Explore Assignments](#assignment-breakdown) | [Connect](https://www.linkedin.com/in/mayuresh-ahire-ab079b2a3/)**

</div>
