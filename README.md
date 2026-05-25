# EyeT4Empathy-Modeling
EyeT4Empathy is a research project from Oslo Metropolitan University that explores the relationship between empathy and eye-tracking behavior. This repository was created as a personal educational project to learn and practice machine learning workflows for behavioral data.

This project analyzes the EyeT4Empathy dataset to explore whether gaze-derived and pupil-diameter features can model post-task empathy scores.

## Project Aim

The goal was to process multi-file eye-tracking data, extract behavioral features, and evaluate whether these features are associated with post-task empathy scores.

The main research question was:
1. Are eye-tracking features associated with post-task empathy scores after accounting for baseline empathy?

## Dataset

The project uses the public EyeT4Empathy dataset, which includes eye-movement recordings and pre/post empathy questionnaire scores from 60 participants.

Raw data are not included in this repository.

## Methods

- Questionnaire data preprocessing
- Participant ID matching
- Eye-tracking file parsing
- Fixation, saccade, gaze-position, pupil-diameter, and temporal feature extraction
- Participant-level feature aggregation
- Exploratory data analysis
- ML models

## Models Compared

- Dummy Regressor
- Ridge Regression
- Elastic Net
- Random Forest Regressor

The Random Forest Regressor produced the best cross-validated performance in this exploratory analysis.

## Tools

Python, pandas, NumPy, matplotlib, scipy, scikit-learn.

## Acknowledgments

Some aspects of the eye-tracking preprocessing and feature engineering workflow were inspired by publicly available Kaggle notebooks using the EyeT4Empathy dataset. The preprocessing pipeline, feature selection, statistical analyses, and machine learning approach were adapted and extended for the present exploratory project.

Reference:
- [Eye-t4 Empathy - Weekend Project](https://www.kaggle.com/code/mahendrasinghrajpoot/eye-t4-empathy-weekend-project)

## Disclaimer

This project is exploratory. Results should not be interpreted as a validated predictive model of empathy.
