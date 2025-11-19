# Student Pass Prediction — K-Nearest Neighbors (KNN) Classifier

This project predicts whether a student will pass or fail based on their academic performance using a K-Nearest Neighbors (KNN) Classifier.

## Project Overview

The goal of this project is to build a classification model that determines whether a student will pass based on their:

Math score

Reading score

Writing score

We use the StudentsPerformance.csv dataset and create a new column:

passed = 1  if average score >= 70  
passed = 0  otherwise

## Data Import and Preparation

Loaded the dataset using Pandas

Calculated the average score

Created a binary target column passed

Selected the feature columns:

math_score

reading_score

writing_score

Selected the target column: passed

## Preprocessing

KNN requires scaled features, so preprocessing included:

Splitting the dataset into training and testing sets

Applying feature scaling using:

StandardScaler()

## Train/Test Split

Performed using:

test_size = 0.25  
random_state = 42

## Model Training

Trained a K-Nearest Neighbors Classifier with parameters such as:

n_neighbors = K_VALUE   # example: 5
metric = "minkowski"
p = 2    # Euclidean distance


The optimal value of k may have been determined by testing multiple values.

### Author

Ali Shahab Pour
Email: alishahabpour19@gmail.com

GitHub: https://github.com/spisher