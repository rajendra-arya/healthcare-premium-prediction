# 🏥 Healthcare Insurance Premium Prediction

An end-to-end machine learning application that predicts healthcare insurance premiums using customer demographics, lifestyle, and medical information.

During model evaluation, prediction performance differed significantly for younger customers. To address this, the project uses **age-based model segmentation** and incorporates a **Genetic Risk** feature before deploying the solution as an interactive **Streamlit** web application.

🌐 **Live Demo:** https://premium-predict.streamlit.app/

---

## Application Preview

![Healthcare Premium Prediction](assets/app-preview.png)


---

## Project Overview

Insurance premium prediction is a regression problem where multiple demographic, lifestyle, and medical factors influence the final premium.

Rather than relying on a single predictive model, this project follows an iterative machine learning workflow:

- Build a baseline prediction model
- Analyze model performance
- Segment customers by age
- Introduce business-driven features
- Retrain and compare models
- Deploy the best-performing solution

This mirrors a practical machine learning development process where model improvements are driven by evaluation and feature engineering instead of simply trying different algorithms.

---

## Features

- Predict healthcare insurance premiums in real time
- Age-based model selection (Young vs. Adult customers)
- Genetic Risk feature integration
- Automated preprocessing pipeline
- Interactive Streamlit web application
- Exported trained models and preprocessing artifacts for inference

---

## Machine Learning Workflow

```
Raw Dataset
      │
      ▼
Data Preprocessing
      │
      ▼
Baseline Model
      │
      ▼
Model Evaluation
      │
      ▼
Age-Based Model Segmentation
      │
      ▼
Feature Engineering
(Genetic Risk)
      │
      ▼
Retraining
      │
      ▼
Model Export
      │
      ▼
Streamlit Deployment
```

---

## Tech Stack

### Machine Learning

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost

### Application

- Streamlit
- Joblib

### Development Tools

- uv
- Git
- GitHub

---

## Project Structure

```text
healthcare-premium-prediction/
│
├── artifacts/          # Trained models & preprocessing artifacts
├── notebooks/          # Model development notebooks
├── utils/              # Prediction pipeline
├── app.py              # Streamlit application
├── pyproject.toml
├── uv.lock
└── README.md
```

---

## Running the Project

Clone the repository

```bash
git clone https://github.com/rajendra-arya/healthcare-premium-prediction.git
```

Navigate into the project

```bash
cd healthcare-premium-prediction
```

Install dependencies

```bash
uv sync
```

Run the application

```bash
streamlit run app.py
```

---

## Future Improvements

- Improve prediction accuracy with additional business features
- Add model explainability
- Containerize with Docker
- Build a REST API for inference
- Add CI/CD pipeline

---

## Author

**Rajendra Arya**

GitHub: https://github.com/rajendra-arya