# 🎓 Student Performance Prediction System

An end-to-end Machine Learning project that predicts student exam performance using demographic and academic features.

This project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model building, evaluation, and optional deployment.

---

## 📌 Project Overview

Educational institutions can use data-driven insights to identify factors affecting student performance.

This project:
- Analyzes student exam data
- Identifies key performance indicators
- Builds regression models to predict exam scores
- Compares multiple ML algorithms

---

## 📊 Dataset Information

`Data set link : https://www.kaggle.com/datasets/prajwalkanade/student-performance-prediction-dataset`

Dataset Source: Kaggle – Students Performance in Exams

Features:

| Feature | Description |
1. STUDENT ID: A unique identifier assigned to each student in the dataset, enabling individual tracking and analysis.

2. Student_Age: The age of the student at the time of data collection, providing insight into the age distribution of the student population.

3. Sex: The gender of the student, typically categorized as male or female, which can be used for gender-based analysis of academic performance.

4. Graduated High-School Type: Describes the type of high school from which the student graduated, such as public, private, or specialized institutions. This attribute can help assess the influence of high-school background on student performance.

5. Scholarship Type: Indicates whether the student received any scholarships or financial aid for their education, which can be relevant for assessing the impact of financial support on academic outcomes.

6. Additional Work: Represents whether the student is involved in any additional work or part-time employment alongside their studies, which may impact study hours and overall performance.

7. Sports Activity: Indicates whether the student participates in sports activities, which can provide insights into the relationship between physical activities and academic performance.

8. Transportation: Describes the mode of transportation used by the student to commute to school, which may have implications for punctuality and attendance.

9. Weekly Study Hours: The number of hours per week that the student dedicates to studying, reflecting their study habits and potential commitment to academics.

10. Attendance: Reflects the student's attendance record, which can be an essential factor in determining their engagement and participation in classes.

11. Reading: Represents the student's performance or scores in reading-related subjects or assessments.

12. Notes: Reflects the student's performance or scores in note-taking-related subjects or assessments.

13. Listening in Class: Represents the student's performance or scores in class listening-related subjects or assessments.

14. Project Work: Indicates whether the student is involved in project work or assignments, which can be a significant component of their overall grade.

16. Grade: The final grade or academic performance measure for each student, which serves as the predictive target for analysis. This is often the attribute of interest for building predictive models.

---

## 🎯 Objective

To predict student academic performance using Machine Learning models and evaluate which factors most influence results.

---

## 🧠 Machine Learning Workflow

1. Data Collection  
2. Data Cleaning  
3. Exploratory Data Analysis  
4. Feature Encoding  
5. Model Training  
6. Model Evaluation  
7. Model Comparison  

---

## 🤖 Models Used

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting
- XGBoost (Optional)

---

## 📈 Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📂 Project Structure

```
Student-Performance-Prediction-System/
│
├── data/
│   └── StudentsPerformance.csv
│
├── notebooks/
│   └── student.ipynb
│
│
├── app.py
├── requirements.txt
└── README.md
```

---

## 🚀 Installation & Setup

Clone the repository:

```bash
git clone https://github.com/sumitkumar1233edeedad/Student-Performance-Prediction-System.git
cd Student-Performance-Prediction-System
```

Create virtual environment (recommended):

```bash
python -m venv venv
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 🧪 Run the Project

To train the model:

```bash
python train.py
```

To run application (if using Streamlit):

```bash
streamlit run app.py
```

---

## 📊 Key Insights

- Test preparation course significantly improves scores
- Parental education level impacts performance
- Reading and writing scores are highly correlated
- Lunch type correlates with academic outcomes

---

## 💼 Skills Demonstrated

- Data Analysis
- Feature Engineering
- Supervised Learning
- Model Evaluation
- Git & GitHub
- Project Structuring

---

## 🔮 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Model deployment (Streamlit / Flask)
- Docker containerization
- CI/CD integration

---

## 👨‍💻 Author

Sumit Kumar  
Machine Learning Enthusiast 🚀

---

## 📜 License

This project is for educational and portfolio purposes.