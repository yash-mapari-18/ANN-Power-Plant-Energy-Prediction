# ⚡ Power Plant Energy Output Prediction using ANN

## 📌 Project Overview

This project focuses on predicting electrical energy output of a power plant using an Artificial Neural Network (ANN) built with PyTorch.

The model learns the relationship between environmental conditions and electrical energy output using historical data.

The main objective is to understand and implement a complete ANN regression workflow, from data preprocessing to model evaluation.

## 🎯 Problem Statement

Predict the electrical energy output (PE) of a power plant based on four environmental input features:

- Ambient Temperature (AT)
- Exhaust Vacuum (V)
- Ambient Pressure (AP)
- Relative Humidity (RH)

The target variable is Power/Energy Output (PE).

## 🛠️ Technologies & Libraries

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## 📊 Dataset Description

The dataset contains five columns:

| Feature | Description |
|---|---|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |
| PE | Electrical Energy Output (Target) |

## ⚙️ Project Workflow

1. Importing required libraries.
2. Loading and exploring the dataset.
3. Checking missing values.
4. Separating input features (X) and target variable (y).
5. Splitting data into training and testing sets.
6. Feature scaling using StandardScaler.
7. Converting data into PyTorch tensors.
8. Creating TensorDataset and DataLoader.
9. Building an ANN architecture.
10. Training the model using backpropagation.
11. Using Adam optimizer and MSE loss function.
12. Visualizing training and evaluation loss.
13. Evaluating predictions using MSE and R² Score.
14. Comparing actual and predicted values.

## 🧠 ANN Architecture

The Artificial Neural Network consists of:

- Input Layer: 4 neurons (input features)
- Hidden Layer 1: 6 neurons with ReLU activation
- Hidden Layer 2: 6 neurons with ReLU activation
- Output Layer: 1 neuron

**Model Configuration:**
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Epochs: 100
- Batch Size: 32
- Learning Rate: PyTorch Adam default

## 📈 Model Evaluation

The model is evaluated using:

- Mean Squared Error (MSE)
- R² Score

A training and evaluation loss curve is also plotted to observe model learning behavior.

## 📚 Learning Outcomes

Through this project, I explored:

- Fundamentals of Artificial Neural Networks.
- ANN implementation using PyTorch.
- Forward propagation and backpropagation.
- Activation functions and hidden layers.
- Loss functions and optimizers.
- Model training and evaluation.
- Regression performance metrics.

## 👨‍💻 Author

**Yash Mapari**

Computer Engineering Student | Learning Artificial Intelligence and Machine Learning

---

⭐ This project is part of my journey of learning Deep Learning and Artificial Neural Networks.