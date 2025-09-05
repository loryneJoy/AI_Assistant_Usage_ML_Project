# 🤖 Student AI Assistant Usage – Analysis & Prediction

## 📌 About the Project

This notebook looks into **how students interact with AI assistants** in their daily academic work. The goal was twofold:

1. Explore usage behavior (session lengths, task types, student levels).
2. Build and compare **machine learning models** to see if we can predict patterns from the data.

It’s part data exploration, part machine learning experiment.

## 🗂️ Dataset Description

The dataset used is `ai_assistant_usage_student_life.csv`, which contains information about how students use AI tools. Key columns include:

* **SessionLengthMin** – Duration of each assistant session (in minutes).
* **TotalPrompts** – Number of prompts or queries submitted in a session.
* **StudentLevel** – Academic level of the student (e.g., undergraduate, postgraduate).
* **Discipline** – Field of study (e.g., Engineering, Humanities, Sciences).
* **TaskType** – The type of task performed (e.g., homework, project, research).

This mix of numerical and categorical features makes the dataset suitable for both **exploratory data analysis (EDA)** and **classification modeling**.

## 🔎 What I Did

1. **Data Exploration**

   * Loaded and inspected the dataset.
   * Checked shape, datatypes, missing values, and summary stats.
   * Looked at the spread of session times and common student tasks.

2. **Visual Analysis**

   * Histograms for session length distribution.
   * Frequency plots for task types and student categories.
   * Grouped averages (e.g., average session length by student level).

3. **Preprocessing**

   * Encoded categorical variables (label & one-hot encoding).
   * Split into train and test sets.

4. **Model Building**

   * Tried out several classifiers:

     * Logistic Regression
     * Decision Tree
     * Random Forest
     * KNN
     * Naive Bayes
     * Gradient Boosting
     * XGBoost

5. **Evaluation**

   * Compared models with:

     * Accuracy score
     * Confusion matrix
     * Classification report

## 🚀 Running the Notebook

1. Clone this repo:

   ```bash
   git clone https://github.com/loryneJoy/AI_Assistant_Usage.git
   cd AI_Assistant_Usage
   ```
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Open Jupyter or Colab and run the notebook:

   ```bash
   jupyter notebook AI_ASSISTANT_USAGE.ipynb
   ```

## 🛠️ Tech Stack

* **Python** (Pandas, NumPy, Matplotlib, Seaborn)
* **Scikit-learn** for ML models
* **XGBoost** for boosting performance
* **Google Colab** for running the notebook

## 📊 Key Takeaways

* Certain student tasks dominate AI assistant use.
* Session length varies significantly across levels.
* Among models tested, some consistently outperformed others in prediction accuracy.

## 🌱 Next Steps

* Tune hyperparameters to squeeze more accuracy.
* Build a dashboard for interactive exploration.
* Deploy the best model into a simple web app for real use.
