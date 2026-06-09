# british-airways-customer-booking-prediction
Machine Learning project using Random Forest Classifier to predict customer booking completion for British Airways based on booking behavior and flight information.
# British Airways Customer Booking Prediction

## Overview

This project was completed as part of the British Airways Data Science Virtual Experience Program.

The objective was to build a machine learning model capable of predicting whether a customer will complete a flight booking based on their booking behavior and travel information.

---

## Business Problem

British Airways receives a large number of booking inquiries. Understanding which customers are likely to complete a booking can help:

- Improve marketing campaigns
- Personalize customer experiences
- Increase booking conversion rates
- Optimize revenue generation

---

## Dataset

The dataset contains customer booking information including:

- Purchase lead time
- Flight duration
- Flight hour
- Length of stay
- Number of passengers
- Booking origin
- Trip type
- Additional service preferences

Target Variable:

`booking_complete`

- 1 = Booking Completed
- 0 = Booking Not Completed

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

## Machine Learning Workflow

### Data Preprocessing

- Converted flight day into numerical format
- Encoded categorical variables using Label Encoding
- Split dataset into training and testing sets

### Model

Random Forest Classifier

Parameters:

```python
n_estimators = 100
max_depth = 10
random_state = 42
```

### Evaluation

Cross-validation was performed using ROC-AUC scoring.

---

## Key Findings

The most influential factors affecting booking completion were:

1. Purchase Lead Time
2. Flight Hour
3. Length of Stay
4. Flight Duration

Booking origin showed relatively low predictive power.

These findings indicate that travel timing and itinerary characteristics are more important than customer location when predicting booking completion.

---

## Results

The model identified meaningful booking patterns and highlighted the importance of:

- Early booking behavior
- Flight scheduling
- Trip duration

Future improvements could include:

- Customer loyalty information
- Historical booking behavior
- Customer demographics
- Additional behavioral features



---

## Author

Mohammed Zeeshan Ali Haider

Artificial Intelligence & Data Science Student
