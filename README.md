# 🧠 DL Experiment 5: Multi-Input Multi-Output Model

## 🎯 Aim

To design and implement a deep learning model that accepts multiple inputs and produces multiple outputs using the Keras Functional API, along with basic hyperparameter tuning.

---

## 📌 Objective

* Understand multi-input and multi-output architectures
* Learn Keras Functional API
* Perform simple hyperparameter tuning
* Analyze model performance

---

## 📊 Dataset

Synthetic dataset generated using NumPy:

* **Input 1:** 5 numerical features
* **Input 2:** 3 numerical features
* **Output 1:** Binary classification (0 or 1)
* **Output 2:** Regression (continuous value)

---

## 🏗️ Model Architecture

* Two separate input layers
* Individual dense layers for each input
* Concatenation layer to merge inputs
* Shared dense layers
* Two output layers:

  * Classification output (Sigmoid)
  * Regression output (Linear)

---

## ⚙️ Hyperparameter Tuning

Two configurations were tested:

| Configuration | Neurons | Learning Rate |
| ------------- | ------- | ------------- |
| Config 1      | 64      | 0.001         |
| Config 2      | 128     | 0.0005        |

---

## 📈 Results

### 🔹 Configuration 1

* Classification Accuracy: ~83.7%
* Regression MAE: ~5.08

### 🔹 Configuration 2

* Classification Accuracy: ~84.0%
* Regression MAE: ~7.05

---

## 📊 Observations

* Both configurations performed similarly for classification
* Configuration 1 achieved better regression performance
* Increasing neurons improved classification slightly but increased regression error

---

## ✅ Conclusion

The model successfully handled multiple inputs and outputs.
Hyperparameter tuning showed trade-offs between classification accuracy and regression performance.

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Google Colab

---

## 📁 Project Structure

```
DL-Exp5-Multi-Input-Multi-Output-Model/
│
├── exp5.ipynb
└── README.md
```

---

## 🚀 Output

The model was trained for 3 epochs and produced valid classification accuracy and regression predictions, demonstrating correct implementation of the concept.

---
