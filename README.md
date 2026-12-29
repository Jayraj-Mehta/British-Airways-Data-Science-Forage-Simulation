# British Airways Data Science Job Simulation – Forage

A data science project completed as part of the **British Airways Data Science Job Simulation** hosted on [Forage](https://www.theforage.com/simulations/british-airways/data-science-yqoz).

The simulation focuses on two important business challenges faced by British Airways:

1. Estimating passenger demand for airport lounges at Heathrow Terminal 3 to support future capacity planning.
2. Understanding customer booking behaviour and predicting whether a customer will successfully complete a flight booking.

The project applies data analysis, statistical techniques, feature engineering, and machine learning to airline operational and customer booking datasets.

---

## 1. Project Overview

The simulation involves working on two different business problems from the perspective of a data science team at British Airways.

**Business Problem 1 – Lounge Demand Estimation**

British Airways needs to plan lounge capacity and anticipate passenger demand at Heathrow Terminal 3. By analysing flight schedules, aircraft configurations, destinations, and departure times, a reusable lookup table can be developed to estimate the proportion of passengers eligible for different lounge access tiers.

**Business Problem 2 – Customer Booking Prediction**

British Airways wants to better understand customer purchasing behaviour and identify the factors that influence whether customers complete their flight bookings.

Using historical customer booking data, the objective is to explore customer behaviour, engineer meaningful features, develop a predictive classification model, and identify the variables that influence booking completion.

## 2. Project Workflow & Tasks

The Forage simulation consists of two practical tasks.

### Task 1 – Modelling Lounge Eligibility at Heathrow Terminal 3

**Objective:** Develop a reusable lookup table to estimate lounge eligibility across different flight categories and support future airport lounge capacity planning.

**Dataset:** British Airways Summer Schedule Dataset

The dataset contains 10,000 flight records with information about flight schedules, destinations, aircraft types, seat capacities, and lounge eligibility.

**Activities performed:**

- Imported and explored the British Airways summer flight schedule dataset using Python-compatible Excel data tools.
- Examined flight characteristics, including departure times, destinations, haul categories, aircraft types, and passenger seat capacities.
- Explored the relationship between flight characteristics and lounge eligibility.
- Grouped flights using three major characteristics:
  - Time of Day
  - Haul (Short-haul and Long-haul)
  - Arrival Region
- Analysed the distribution of lounge-eligible passengers across different categories.
- Prepared a reusable lookup table containing the percentage distribution of passengers across three lounge eligibility tiers.
- Documented the grouping methodology, assumptions, and justification for the selected categories.
- Considered how the lookup table could be reused for future or changing flight schedules.

**Deliverables:**

- `British Airways Summer Schedule Dataset - Forage Data Science Task 1.xlsx`
- `Lounge Eligibility Lookup Template - Task 1.xlsx`

The lookup workbook contains two sheets:

- **Lounge Eligibility Lookup Table:** Grouping categories, example destinations, and eligibility percentages for Tier 1, Tier 2, and Tier 3.
- **Justification:** Explanation of the grouping methodology and assumptions.

### Task 2 – Predicting Customer Buying Behaviour

**Objective:** Develop a machine learning model to predict whether a customer will complete a flight booking and identify the most influential factors behind booking behaviour.

**Dataset:** `customer_booking.csv`

The dataset contains 50,000 customer booking records and 14 variables describing passenger information, booking characteristics, flight details, and booking completion status.

**Activities performed:**

**1. Exploratory Data Analysis (EDA)**

- Loaded and explored the customer booking dataset using Pandas.
- Examined dataset dimensions, column names, data types, and missing values.
- Used descriptive statistics to understand numerical variables.
- Analysed categorical variables such as sales channel, trip type, flight day, and booking origin.
- Examined the distribution of completed and uncompleted bookings.
- Investigated relationships between booking characteristics and booking completion.
- Used visualizations such as KDE plots and stacked bar charts.
- Applied Chi-square statistical tests to examine associations between categorical variables and booking completion.

**2. Feature Engineering**

- Grouped flight departure days into weekdays and weekends for exploratory analysis.
- Created a `RoundTrip` indicator from the trip type variable.
- Extracted origin and destination codes from flight routes.
- Applied logarithmic transformations to `purchase_lead` and `length_of_stay` using `log1p()`.
- Categorized flight departure hours into AM and PM.
- Grouped the eight most frequent booking origin countries and classified the remaining countries as `Other`.
- Selected relevant variables for predictive modelling.
- Applied one-hot encoding to categorical variables using Pandas.

**3. Predictive Modelling**

- Separated independent variables (features) from the target variable (`booking_complete`).
- Split the dataset into training and testing sets using an 80:20 ratio.
- Used stratified sampling to preserve the target class distribution.
- Implemented a Random Forest Classifier using Scikit-learn.
- Addressed class imbalance using `class_weight='balanced'`.
- Configured the model with a maximum tree depth of 10.
- Trained the model and generated booking completion predictions and probabilities.

**4. Model Evaluation**
Evaluated model performance using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC
- Precision-Recall AUC (PR-AUC)

**5. Model Interpretability**

- Used SHAP (SHapley Additive exPlanations) to interpret model predictions.
- Applied TreeExplainer to the trained Random Forest model.
- Sampled 200 observations from the test dataset for SHAP analysis.
- Generated SHAP summary and feature importance bar plots.
- Identified influential variables affecting booking completion predictions.

**Deliverables:**

- `DS Task.ipynb`
- `customer_booking.csv`
- `PowerPoint Template - Task 2.pptx`

## 3. Model Performance

The Random Forest model was evaluated on a test dataset containing 10,000 observations.

**Evaluation Results**

| Metric              |  Score |
| ------------------- | -----: |
| Accuracy            |    74% |
| ROC-AUC             | 0.7651 |
| PR-AUC              | 0.3596 |
| Precision (Class 1) |   0.31 |
| Recall (Class 1)    |   0.65 |
| F1-score (Class 1)  |   0.42 |

**Classification Report**

| Metric    | Class 0 | Class 1 |
| --------- | ------: | ------: |
| Precision |    0.92 |    0.31 |
| Recall    |    0.75 |    0.65 |
| F1-score  |    0.83 |    0.42 |

*Class 0 represents bookings not completed, while Class 1 represents completed bookings.*

The model achieved 74% overall accuracy and a 0.7651 ROC-AUC score. However, the precision for completed bookings was relatively low at 0.31, indicating that a considerable proportion of positive predictions were incorrect.

The recall of 0.65 indicates that the model identified approximately 65% of actual completed bookings.

These results highlight the importance of evaluating multiple classification metrics, particularly when dealing with an imbalanced target variable.

## 4. Repository Structure

The repository is organized into two task folders corresponding to the practical activities completed during the simulation.

```text
British Airways Simulation Project/
│
├── README.md
│
├── Task 1/
│   ├── British Airways Summer Schedule Dataset - Forage Data Science Task 1.xlsx
│   └── Lounge Eligibility Lookup Template - Task 1.xlsx
│
└── Task 2/
    ├── customer_booking.csv
    ├── DS Task.ipynb
    └── PowerPoint Template - Task 2.pptx
```

## 5. Technologies & Libraries Used

| Technology / Library | Purpose                                                |
| -------------------- | ------------------------------------------------------ |
| Python               | Primary programming language                           |
| Jupyter Notebook     | Interactive development and analysis                   |
| Microsoft Excel      | Exploring flight schedules and preparing lookup tables |
| Microsoft PowerPoint | Presenting analytical findings                         |
| Pandas               | Data manipulation and analysis                         |
| NumPy                | Numerical computations and transformations             |
| Matplotlib           | Data visualization                                     |
| Seaborn              | Statistical data visualization                         |
| SciPy                | Chi-square statistical testing                         |
| Scikit-learn         | Machine learning and model evaluation                  |
| SHAP                 | Model interpretability and feature importance          |

## 6. How to Run the Project

### Prerequisites

Install Python and Jupyter Notebook.

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn shap openpyxl jupyter
```

### Clone the Repository

```bash
git clone https://github.com/Jayraj-Mehta/British-Airways-Data-Science-Forage-Simulation.git
```

Navigate to the project directory:

```bash
cd "British Airways Simulation Project"
```

### Run the Notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to:

```text
Task 2/DS Task.ipynb
```

Execute the notebook cells sequentially to reproduce the exploratory analysis, feature engineering, model training, evaluation, and SHAP visualizations.

**Note:** Run the notebook from the `Task 2` directory so that the relative path to `customer_booking.csv` works correctly.

The Excel workbooks in Task 1 can be opened directly using Microsoft Excel or compatible spreadsheet software. The PowerPoint presentation can also be opened directly.

## 7. Key Skills Demonstrated

- Exploratory Data Analysis (EDA)
- Data Cleaning and Preprocessing
- Statistical Hypothesis Testing
- Chi-square Analysis
- Data Visualization
- Feature Engineering
- Categorical Variable Encoding
- Logarithmic Transformations
- Customer Behaviour Analysis
- Lounge Demand Estimation
- Business-oriented Data Modelling
- Supervised Machine Learning
- Random Forest Classification
- Handling Class Imbalance
- Model Evaluation and Validation
- ROC-AUC and Precision-Recall Analysis
- Model Interpretability using SHAP
- Feature Importance Analysis
- Business Communication and Presentation

## 8. Learning Outcomes

Through this simulation, I gained practical experience in applying data science techniques to airline industry challenges.

Some of my key takeaways include:

- Understanding how data science can support airline operations and strategic planning.
- Learning how flight schedules, aircraft configurations, and passenger eligibility can be used to estimate airport lounge demand.
- Developing reusable lookup tables to support future operational planning.
- Understanding customer booking behavior through exploratory data analysis and statistical testing.
- Applying feature engineering techniques to improve the representation of customer booking data.
- Building a Random Forest classification model to predict booking completion.
- Understanding the challenges of working with imbalanced classification datasets.
- Evaluating model performance using precision, recall, F1-score, ROC-AUC, and PR-AUC.
- Using SHAP to interpret machine learning predictions and identify influential features.
- Communicating analytical findings through business-oriented presentations.

## 9. Acknowledgements

This project was completed as part of the **British Airways Data Science Job Simulation**, hosted by Forage.

- **Organization:** British Airways
- **Platform:** [Forage](https://www.theforage.com/)
- **Program:** [British Airways Data Science Job Simulation](https://www.theforage.com/simulations/british-airways/data-science-yqoz)
- **Project Focus:** Lounge Eligibility Modelling and Customer Booking Prediction

---

*This repository represents my practical work and learning outcomes from the virtual job simulation. It is an educational project and does not represent an actual British Airways client engagement or a production-ready operational or booking prediction system.*