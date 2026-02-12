# Machine Learning Task 3 (2026)
## Resume / Candidate Screening System  
**By Future Interns**

---

##  About the Task
Recruiters and HR teams receive hundreds of resumes for a single job role.  
Manually screening resumes is time-consuming, inconsistent, and inefficient.

This project builds a **Machine Learning–based Resume Screening System** that automatically:
- Analyzes resume text
- Matches resumes with a given job description
- Ranks candidates based on relevance
- Identifies matched and missing skills

This is a real-world use case commonly implemented in **Applicant Tracking Systems (ATS)**.

---

##  Objective
To develop an NLP-based system that can:
- Parse and clean resume text
- Match resumes to a job role
- Rank candidates using similarity scores
- Identify skill gaps for better hiring decisions

---

##  Dataset Used
**Resume Dataset (Kaggle)**  
https://www.kaggle.com/datasets/snehaanbhawal/resume-dataset  

The dataset contains resume text along with job category labels.

>  Note: The dataset file is not uploaded to GitHub due to size constraints.  
> Please download the dataset from the link above and place it inside the `data/` folder before running the notebook.

---

##  Tools & Technologies
- Python  
- Jupyter Notebook  
- Pandas, NumPy  
- NLTK  
- Scikit-learn  
- TF-IDF Vectorizer  
- Cosine Similarity  

---

##  Approach
- Selected resume text as input data
- Cleaned text using lowercasing, punctuation removal, and stopword removal
- Converted resume text into numerical features using TF-IDF
- Classified resumes into job categories using Logistic Regression
- Matched resumes with a job description using cosine similarity
- Ranked candidates based on match scores
- Performed skill gap analysis to identify missing skills

---

##  Results & Insights
- Resumes are ranked based on relevance to the job description
- The system highlights matched and missing skills
- Example output:
  - **Matched Skills:** Python, Machine Learning, SQL, Pandas  
  - **Missing Skills:** NumPy  

This enables recruiters to quickly shortlist the most suitable candidates.

---

##  Business Use Case
This system helps organizations to:
- Reduce manual resume screening time
- Rank candidates objectively
- Identify skill gaps early
- Improve hiring efficiency and decision-making

---

##  Conclusion
This project demonstrates how NLP and Machine Learning can be applied to automate resume screening.  
By combining resume classification, similarity-based ranking, and skill gap analysis, the system provides actionable insights for HR teams.


