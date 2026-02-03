# Job Application Screening System (ML Project)

## 📌 Project Description
This project is an end-to-end Machine Learning application that predicts whether a job applicant is **suitable or not** based on their profile details.

The model helps automate the **initial screening process** in recruitment by analyzing candidate features and providing a prediction through a simple **Gradio web interface**.

This project demonstrates the complete ML pipeline:  
data preprocessing → model training → evaluation → deployment UI.

---

## ⚙️ Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Gradio  

---

## 🧠 Machine Learning Workflow
1. Data cleaning and preprocessing  
2. Feature selection & encoding  
3. Train-test split  
4. Model training using ML algorithms  
5. Performance evaluation  
6. User interface using Gradio
   

## 🤖 Models Used
Two machine learning models were trained and compared:

- **Linear Regression** – used as a baseline model  
- **Random Forest Regressor** – used to improve performance by capturing non-linear patterns

The Random Forest model performed better than Linear Regression and was selected for prediction in the final application.


---

## 🚀 How to Run the Project

```bash
pip install -r requirements.txt
python app.py
