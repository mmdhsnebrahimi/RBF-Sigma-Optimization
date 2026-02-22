# Artificial Neural Networks: RBF Sigma Optimization 🎯🧠

## Overview
This repository focuses on the analytical implementation of a Radial Basis Function (RBF) Neural Network. The primary objective is to perform binary classification on a 2D dataset while rigorously evaluating the impact of different spread parameter (Sigma) strategies on the network's learning capability and overall performance.

## The Dataset
The project utilizes a 2D dataset consisting of 863 data points. It presents a binary classification challenge where the model must learn the complex decision boundary separating the two classes based strictly on two continuous input features (`x1` and `x2`).

## Key Features & Workflow
* **RBF Network Architecture:** Designing a custom neural network utilizing Gaussian radial basis functions to effectively handle non-linear classification boundaries.
* **Sigma Strategy Analysis:** A deep dive into hyperparameter tuning by comparing various strategies for setting the RBF width (Sigma):
  * Testing multiple **Fixed Sigma** values (e.g., 0.5, 1.0, and 2.0) to observe variance in performance.
  * Implementing an **Adaptive Sigma** approach to dynamically adjust the spread based on data distribution.
* **Performance Comparison:** Evaluating each strategy systematically using critical metrics, specifically Accuracy and F1-Score, to identify the most robust model configuration.
* **Metric Visualization:** Generating detailed summary tables and charts to visually compare how different Sigma values dictate the network's predictive power.

## Technologies Used
* **Python 3**
* **Jupyter Notebook**
* **NumPy & Pandas** (For data manipulation and core mathematical computations)
* **Matplotlib** (For generating performance charts and comparative visualizations)
