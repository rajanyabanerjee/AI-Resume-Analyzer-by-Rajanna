# AI Resume Analyzer by Rajanna Banerjee

## 📌 Overview

This project is an AI-based Resume Analyzer that uses Natural Language Processing (NLP) techniques to extract and analyze information from resumes. It helps in identifying key skills, evaluating candidates, and providing useful insights for both job seekers and recruiters.

## 🚀 Key Features

* Resume parsing from PDF files
* Skill extraction using NLP
* Match percentage calculation
* Strengths and weaknesses analysis
* User-friendly interface built with Streamlit

## 🛠️ Technologies Used

* Python
* Streamlit
* spaCy (NLP)
* Pandas, NumPy
* Scikit-learn

## ▶️ How to Run

1. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

2. Download spaCy model:

   ```
   python -m spacy download en_core_web_sm
   ```

3. Run the application:

   ```
   streamlit run main.py
   ```

## 📊 Functionalities

### 👤 User

* Upload resume
* View extracted skills and details

### 👔 Recruiter

* Upload multiple resumes
* Filter candidates based on skills
* Analyze match percentage

### ⚙️ Admin

* Manage uploaded data
* View feedback

## 📈 Improvements Made

* Improved skill display for better readability
* Added match percentage feature
* Fixed candidate name extraction logic
* Cleaned project structure

## 👨‍💻 Author

**Rajanna Banerjee**


