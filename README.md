Parkinson’s Disease Detection using Machine Learning (XGBoost)
📌 Project Overview

Parkinson’s disease is a progressive neurological disorder that affects movement and speech. Early detection is critical for improving patient care and treatment outcomes.

This project uses machine learning techniques to predict Parkinson’s disease based on biomedical voice measurements.

🎯 Objective

To build a high-performance classification model that can accurately detect Parkinson’s disease using voice feature data.

📊 Dataset Information
Source: UCI Machine Learning Repository
Type: Biomedical voice measurements
Samples: Voice recordings from healthy and Parkinson’s patients
Target Variable:
status = 1 → Parkinson’s Disease
status = 0 → Healthy

⚙️ Technologies Used
Python 🐍
Pandas
NumPy
Scikit-learn
XGBoost
Matplotlib
Google Colab

🧹 Data Preprocessing
Removed unnecessary columns
Split dataset into features and labels
Applied MinMaxScaler (-1 to 1 normalization)
Handled class imbalance using scale_pos_weight
Train-test split (80/20)

🤖 Machine Learning Model
Algorithm: XGBoost Classifier
Hyperparameter tuning using GridSearchCV
Final tuned parameters:
learning_rate = 0.2
max_depth = 5
n_estimators = 100
scale_pos_weight = 147/48

📈 Model Evaluation
✔ Accuracy
~95%
✔ Confusion Matrix
Very low false negatives (important for medical diagnosis)
✔ Classification Report
High precision and recall for Parkinson’s detection
✔ ROC-AUC Score
~0.99 (Excellent separability between classes)
✔ Precision-Recall Analysis
Strong performance even under class imbalance

🧠 Key Insights
The model achieves very high recall for Parkinson’s cases, ensuring minimal missed diagnoses.
Feature scaling improved model stability.
Class imbalance handling significantly improved performance.
Voice biomarker features are strong predictors of Parkinson’s disease.

📊 Results Summary
Metric	Value
Accuracy	~95%
ROC-AUC	~0.99
CV Score	~83%
Model Type	XGBoost Classifier

🚀 Future Improvements
Deploy model using Streamlit or Flask
Add SHAP explainability for feature importance
Try deep learning models for comparison
Collect larger real-world datasets
Convert into a medical decision-support tool

💾 How to Run the Project
Open Google Colab
Upload dataset (parkinsons.data)
Run notebook step-by-step
Install dependencies:
pip install xgboost scikit-learn pandas numpy

📁 Project Structure
Parkinsons-Disease-Detection
│
├── Parkinsons_Disease.ipynb
├── parkinsons_model.pkl
├── README.md
├── dataset (parkinsons.data)
└── images/
    ├── confusion_matrix.png
    ├── roc_curve.png
    └── precision_recall.png
👨‍💻 Author

Ashika P M

B.E. Computer Science Engineering
Passionate about Data Science & Machine Learning
Interested in AI-driven healthcare solutions
⭐ Conclusion

This project demonstrates how machine learning can be used for early detection of Parkinson’s disease using voice biomarkers. The model achieves strong predictive performance and highlights the potential of AI in healthcare diagnostics.
