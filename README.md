# 🚦 Data Generation using Modelling and Simulation for Machine Learning

## 📌 Problem Statement

Real-world data collection is often expensive, time-consuming, and noisy. In many domains, simulation-based modeling provides an effective alternative for generating large, labeled datasets under controlled conditions.

This project aims to:

- Generate synthetic data using simulation
- Perform multiple simulation runs with varying parameters
- Train and compare multiple machine learning models
- Identify the best-performing model using evaluation metrics

---

## 🛠️ Simulation Tool Used: SimPy

### 🔍 Overview

SimPy is a process-based discrete-event simulation framework implemented in Python. It is widely used for modeling queuing systems, traffic flow, and resource-sharing systems.

In this project, SimPy was used to simulate a simplified traffic congestion system and generate synthetic data for machine learning.

### ✅ Why SimPy?

- Pure Python library
- Easy integration with Google Colab
- Suitable for discrete-event system modeling
- Fast and scalable for repeated simulations
- Widely used in academic research

---

## 🧩 Simulation Model Description

The simulated system represents a single-lane road segment modeled as a queuing system:

- Vehicles arrive randomly
- Only one vehicle can be serviced at a time
- Vehicles wait in a queue until serviced

### 📐 Modeling Assumptions

- Vehicle arrivals follow an exponential distribution
- Service time represents the time taken to clear the road
- Congestion is captured through vehicle waiting time

This abstraction enables controlled experimentation and reproducible synthetic data generation.

---

## ⚙️ Simulation Parameters and Bounds

| Parameter       | Description                   | Lower Bound | Upper Bound |
|---------------|--------------------------------|------------|------------|
| vehicle_count | Total number of vehicles      | 20         | 200        |
| arrival_rate  | Vehicle arrival rate          | 0.05       | 0.5        |
| service_rate  | Vehicle service rate          | 0.1        | 1.0        |

For each simulation run, parameters were randomly sampled within these bounds.

---

## 📤 Output Variables

| Output Variable     | Description |
|--------------------|------------|
| avg_waiting_time    | Average waiting time of vehicles |
| congestion_level    | Traffic congestion category (Low / Medium / High) |

Congestion levels were assigned using threshold values applied to average waiting time.

---

## 🔄 Data Generation Methodology

A total of **1000 simulation runs** were executed.

For each run:

1. Random simulation parameters were generated.
2. The SimPy environment was initialized.
3. Vehicles were processed through the simulated queue.
4. Average waiting time was computed.
5. Congestion level labels were assigned.
6. Data was stored in a structured dataset.

This ensures scalable and reproducible synthetic data generation.

---

## 🧠 Machine Learning Models Used

The following classification models were trained and evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Gradient Boosting
- Support Vector Machine (SVM)

### 📌 Input Features

- vehicle_count
- arrival_rate
- service_rate
- avg_waiting_time

### 🎯 Target Variable

- congestion_level

---

## 📈 Model Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-score

---

## 📊 Results Summary

| Model               | Accuracy | Precision | Recall | F1-score |
|---------------------|----------|----------|--------|----------|
| Logistic Regression | 0.965    | 0.962    | 0.965  | 0.963    |
| KNN                 | 0.935    | 0.936    | 0.935  | 0.934    |
| Decision Tree       | 1.000    | 1.000    | 1.000  | 1.000    |
| Random Forest       | 1.000    | 1.000    | 1.000  | 1.000    |
| Gradient Boosting   | 1.000    | 1.000    | 1.000  | 1.000    |
| SVM                 | 0.945    | 0.950    | 0.945  | 0.946    |

---

## 🏆 Best Performing Model

Random Forest and Gradient Boosting achieved the highest performance with 100% accuracy.

### Explanation

Tree-based models effectively learn non-linear and rule-based relationships. Since the dataset was generated using a controlled simulation model, these algorithms captured the underlying patterns precisely.

---

## 📌 Explanation for High Accuracy

The high accuracy values result from the deterministic nature of the simulation model:

- Clear parameter-to-output relationships
- Minimal noise
- Controlled environment

This behavior is expected in simulation-based synthetic data generation.

---

## 📉 Limitations

- Simplified traffic scenario
- Real-world uncertainties not modeled (weather, driver behavior, road conditions)
- High accuracy reflects simulation control rather than real-world complexity

---

## ✅ Conclusion

This project demonstrates the effectiveness of modeling and simulation for synthetic data generation in machine learning.

Using SimPy, a traffic congestion system was simulated to generate labeled data. Multiple machine learning models were trained and evaluated, with tree-based models achieving optimal performance.

The project highlights the value of simulation-based approaches when real-world data is limited, costly, or difficult to obtain.
