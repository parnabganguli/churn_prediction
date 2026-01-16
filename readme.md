# Customer Churn Prediction using Artificial Neural Network (ANN)

## 📌 Project Overview

This project focuses on predicting **customer churn** (whether a customer will stay or leave) using an **Artificial Neural Network (ANN)**. The model is trained on a churn dataset, evaluated, and then used to make predictions for new customers. To enhance usability and understanding, **Streamlit** is used to build an interactive web interface for predictions and visualizations.

The project is divided into **three main parts**:

1. **Model Training**
2. **Model Prediction**
3. **Streamlit-based Visualization & Deployment**

---

## 1️⃣ Model Training

* Performed data preprocessing including:

  * Handling missing values
  * Encoding categorical variables
  * Feature scaling
* Built an **Artificial Neural Network (ANN)** using a deep learning framework.
* Trained the model on historical customer data to learn patterns related to churn.
* Evaluated model performance using appropriate metrics (e.g., accuracy).
* Saved the trained model for later use in prediction.

---

## 2️⃣ Model Prediction

* Loaded the trained ANN model.
* Accepted new customer data as input.
* Predicted whether the customer is likely to:

  * **Stay (No Churn)**
  * **Leave (Churn)**
* Output is presented in a clear and interpretable format.

---

## 3️⃣ Streamlit Visualization

* Developed an interactive **Streamlit web application**.
* Features of the app:

  * User-friendly input form for customer details
  * Real-time churn prediction
  * Visual representation of inputs and predictions
* Enables non-technical users to interact with the model easily.

---

## 🛠️ Tech Stack

* **Programming Language:** Python
* **Data Handling & Analysis:** Pandas, NumPy
* **Machine Learning / Deep Learning:**

  * TensorFlow / Keras (ANN Model)
  * Scikit-learn (Preprocessing & utilities)
* **Visualization & Deployment:** Streamlit
* **Development Environment:** Jupyter Notebook / VS Code

---

## 📂 Project Structure (Example)

```
├── data/
│   └── churn_dataset.csv
├── model/
│   └── ann_model.h5
├── app.py              # Streamlit application
├── training.ipynb      # Model training notebook
├── prediction.ipynb    # Model prediction notebook
├── requirements.txt
└── README.md
```

---

## 🚀 How to Run the Project

1. Clone the repository
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit app:

   ```bash
   streamlit run app.py
   ```

---

## 👤 Author Details

**Author:** Parnab Ganguli
**Domain:** Machine Learning | Deep Learning | Data Science
**Project Type:** Academic / Learning Project

---

## ✅ Conclusion

This project demonstrates an end-to-end **machine learning workflow**, from training an ANN model to deploying it using Streamlit. It provides a practical solution for customer churn prediction and showcases skills in deep learning, data preprocessing, and model deployment.

---

✨ *Feel free to extend this project by adding more evaluation metrics, feature importance analysis, or cloud deployment.*
