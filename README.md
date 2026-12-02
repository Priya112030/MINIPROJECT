# Title of the Project

## Explainable AI for Kidney Disease Diagnosis  

This project integrates multiple machine learning algorithms with Explainable Artificial Intelligence (XAI) techniques to classify Chronic Kidney Disease (CKD) into different stages and provide transparent explanations for model predictions.

# About
Explainable AI for Kidney Disease Diagnosis aims to support the early identification and classification of kidney disease using machine learning techniques.

The system analyses patient health-related features and predicts five categories:

* Healthy Kidney

* Mild CKD (Stage 1–2)

* Moderate CKD (Stage 3)

* Severe CKD (Stage 4)

* Kidney Failure (Stage 5)

The project implements five machine learning models: Logistic Regression, Random Forest, Support Vector Machine (SVM), XGBoost, and Explainable Boosting Machine (EBM).

To overcome the black-box nature of machine learning, Explainable AI techniques such as SHAP, LIME, Permutation Importance, and Logistic Regression coefficients are used to identify the features influencing model predictions.

The main objective is to improve model transparency, interpretability, and trust in machine learning-based kidney disease classification.

# Features

★ **Multi-Class Classification:** Classifies kidney health into five categories, from Healthy Kidney to Kidney Failure.

★ **Multiple Machine Learning Models:** Implements Logistic Regression, Random Forest, SVM (RBF), XGBoost, and Explainable Boosting Machine.

★ **SHAP Explainability:** Identifies important features contributing to model predictions.

★ **LIME Explainability:** Provides explanations for individual predictions.

★ **Feature Importance Analysis:** Uses permutation importance to identify influential input features.

★ **Model Performance Evaluation:** Compares models using accuracy, precision, recall, F1-score, confusion matrix, and ROC-AUC where applicable.

★ **Prediction Probability:** Displays the predicted class and its associated probability.

★ **Data Preprocessing:** Handles missing values, categorical encoding, and numerical feature scaling.

# Requirements

### Hardware Requirements
- Processor: Intel or AMD dual-core processor or above.
- RAM: 4 GB minimum (8 GB recommended).
- Storage: 2 GB or more of available storage for project files and datasets.
- Internet connection for installing Python libraries and accessing Google Colab.
  
### Software Requirements
- Operating System: Windows, Linux, or macOS.
- Programming Language: Python 3.x.
- Development Environment: Google Colab or Jupyter Notebook.
- Version Control: Git and GitHub.
  
### Python Libraries
* pandas – Dataset loading and data manipulation.
* numpy – Numerical operations.
* scikit-learn – Machine learning models, preprocessing, and evaluation.
* matplotlib and seaborn – Data visualization.
* xgboost – Gradient boosting classification.
* interpret – Explainable Boosting Machine.
* shap – Model prediction explanations.
* lime – Local prediction explanations.

# System Architecture
  
  <img width="1401" height="246" alt="image" src="https://github.com/user-attachments/assets/b6a37c6b-51af-4ae5-8702-557b7bbaf3ac" />

# Output

### Output1-Dataset Overview
<img width="1090" height="342" alt="image" src="https://github.com/user-attachments/assets/90bacced-8830-46a6-a002-76e2ed5423e7" />

### Output2-Model accuracy results
<img width="332" height="146" alt="image" src="https://github.com/user-attachments/assets/34feb4d4-dcb7-414d-95d0-7f32173b3074" />

### Output3-Classification report for five models
<img width="578" height="273" alt="image" src="https://github.com/user-attachments/assets/26b3d710-2fbd-451e-aa09-5a647448cb90" />
<img width="541" height="272" alt="image" src="https://github.com/user-attachments/assets/a62bc75f-c051-4846-833d-bd19bff1c029" />
<img width="555" height="270" alt="image" src="https://github.com/user-attachments/assets/b6fb10a8-e0f7-4e8d-9fe1-1fa5b10edf54" />
<img width="558" height="288" alt="image" src="https://github.com/user-attachments/assets/a4c7234c-c0f4-4ce3-99fb-68dcea5e3893" />
<img width="600" height="265" alt="image" src="https://github.com/user-attachments/assets/861e7fd4-5c5c-4364-9a8f-9a3128f2d492" />

### Output4-Accuracy of all models
<img width="1282" height="633" alt="image" src="https://github.com/user-attachments/assets/ef4b6e77-34e0-4171-bc50-7c0994507a14" />

### Output5-Precision,Recall,F1 score
<img width="912" height="390" alt="image" src="https://github.com/user-attachments/assets/6edcf3a0-a2f5-47b0-a4ef-a31b15131b71" />

### Output6-ROC curve
<img width="847" height="403" alt="image" src="https://github.com/user-attachments/assets/5e52c329-845e-4395-829f-ea7c2634c5d0" />

### Output7-Confusion matrix for five models
<img width="857" height="391" alt="image" src="https://github.com/user-attachments/assets/398d0341-a033-4e01-8738-949366a60f53" />
<img width="897" height="393" alt="image" src="https://github.com/user-attachments/assets/288dfa56-dedf-45b5-9dd7-5c8cd0e203ee" />
<img width="886" height="390" alt="image" src="https://github.com/user-attachments/assets/653c60fc-5ef7-4cb0-97d7-b92cec6fd878" />
<img width="898" height="383" alt="image" src="https://github.com/user-attachments/assets/a8851e4f-1ab5-4afa-bd7a-65d4552e45e0" />
<img width="890" height="397" alt="image" src="https://github.com/user-attachments/assets/54387b4c-79de-4c9b-a5a3-9cb6e3bc4b2d" />

### Output8-Explainable AI
<img width="495" height="403" alt="image" src="https://github.com/user-attachments/assets/efbe5eac-3853-4a18-83ab-de7c44b9ae61" />

### Output9-Prediction probabilities
<img width="1086" height="487" alt="image" src="https://github.com/user-attachments/assets/6e8a0b75-e610-4db4-9334-24b96cb5688b" />

### Ouput10-Permutation importance
<img width="1256" height="647" alt="image" src="https://github.com/user-attachments/assets/b60b18d3-96d9-4e3d-9aed-cc9d3ddb76ee" />
<img width="1278" height="637" alt="image" src="https://github.com/user-attachments/assets/db6b7492-025f-4147-b2d9-8bdcb90cd260" />

### Output11-SHAP and LIME explanation
<img width="807" height="427" alt="image" src="https://github.com/user-attachments/assets/73435a2e-e53c-40f3-8975-4449987a8f33" />
<img width="857" height="435" alt="image" src="https://github.com/user-attachments/assets/6044317f-8d96-4bb1-bc69-fd9b22d4b0b2" />
<img width="782" height="436" alt="image" src="https://github.com/user-attachments/assets/924fac7c-7cdc-4adb-b1c9-299104abb01b" />

# Results and Impact

The project successfully implements five machine learning algorithms for multi-class Chronic Kidney Disease (CKD) classification and integrates Explainable AI techniques to improve model transparency and interpretability.

The Logistic Regression model achieved approximately 98% accuracy, followed by Explainable Boosting Machine (EBM) with 96% and Random Forest with 92%.

### Model Performance

| Machine Learning Model | Accuracy |
|---|---:|
| Logistic Regression (LR) | **98%** |
| Explainable Boosting Machine (EBM) | **96%** |
| Random Forest (RF) | **92%** |
| Support Vector Machine (SVM) | **75%** |
| XGBoost | **75%** |

### Key Results and Impact

★ **Effective Disease Classification:** Classifies kidney health into five categories: Healthy Kidney, Mild CKD, Moderate CKD, Severe CKD, and Kidney Failure.

★ **Model Performance Evaluation:** Compares five machine learning algorithms using accuracy, precision, recall, F1-score, and confusion matrix.

★ **Improved Interpretability:** Uses SHAP and LIME to explain model predictions and make the decision-making process more understandable.

★ **Important Feature Identification:** Identifies influential medical parameters affecting kidney disease predictions through feature importance analysis.

★ **Transparent Predictions:** Provides individual prediction explanations and prediction probabilities, helping users understand how the model reaches its decisions.

★ **Healthcare Research Contribution:** Demonstrates the potential of Explainable AI in developing more transparent and interpretable machine learning systems for kidney disease classification.

# Articles Published / References
1. S. M. Lundberg and S.-I. Lee, "A unified approach to interpreting model predictions," in Advances in Neural Information Processing Systems (NeurIPS), vol. 30, 2017.

2. M. T. Ribeiro, S. Singh, and C. Guestrin, "'Why should I trust you?': Explaining the predictions of any classifier," in Proc. 22nd ACM SIGKDD Int. Conf. Knowledge Discovery and Data Mining, 2016, pp. 1135–1144.
 
3. H. Nori, S. Jenkins, P. Koch, and R. Caruana, "InterpretML: A unified framework for machine learning interpretability," arXiv preprint arXiv:1909.09223, 2019.
