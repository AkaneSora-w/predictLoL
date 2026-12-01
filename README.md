# PredictLoL — League of Legends Win Prediction

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

> A collaborative academic project developed as part of the Master’s degree program in Computer Science at the University of Salerno (UNISA).

## Overview

PredictLoL is a machine learning project designed to predict the outcome of ranked League of Legends matches at Diamond tier using only information collected during the first 10 minutes of gameplay.

The project investigates how early-game advantages can help predict the winning team through statistical analysis, feature engineering and supervised learning. It also provides an interactive web application for exploring predictions using trained classification models.

## Dataset

The project uses the [League of Legends Diamond Ranked Games (10 min)](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min) dataset available on Kaggle.

The dataset contains early-game statistics collected during the first 10 minutes of Diamond-tier ranked matches.

The `data/` directory includes both the original dataset and the processed training and test sets used for model training and evaluation.

## Key Features

- Exploratory Data Analysis (EDA) of early-game statistics.
- Correlation analysis and reduction of multicollinearity.
- Feature engineering based on differences between the Blue and Red teams.
- Feature scaling and comparison of six classification algorithms.
- Interactive Streamlit interface for match outcome prediction.
- Prediction confidence for models that support probability estimates.

## Machine Learning Workflow

1. **Exploratory Data Analysis:** investigate feature distributions, relationships and correlations.
2. **Data preprocessing:** remove redundant, mirrored and aggregated variables where appropriate.
3. **Feature engineering:** represent relative advantages between the two teams.
4. **Model training:** train supervised binary classifiers and apply feature standardization where required.
5. **Model evaluation:** compare classification models and analyze their performance.
6. **Application:** use serialized models to generate predictions through an interactive interface.

## Models

| Model | Approach |
| --- | --- |
| Logistic Regression | Linear classification |
| Decision Tree | Tree-based classification |
| Random Forest | Ensemble learning |
| Support Vector Machine (SVM) | Margin-based classification |
| K-Nearest Neighbors (KNN) | Instance-based classification |
| Gaussian Naive Bayes | Probabilistic classification |

## Input Features

The project considers early-game information related to team economy, experience, farming, combat and map objectives. Rather than relying on final match statistics, it uses information available at the 10-minute mark.

## Technologies

- **Python** — programming language
- **Pandas and NumPy** — data manipulation and numerical computing
- **Matplotlib and Seaborn** — data visualization
- **scikit-learn** — machine learning and preprocessing
- **Joblib** — model serialization and loading
- **Jupyter Notebook** — experimentation and analysis
- **Streamlit** — interactive web application

## Repository Structure

```text
predictLoL/
├── data/                # Original and processed datasets
├── models/              # Trained models and feature scaler
├── notebooks/           # Analysis and experimentation notebooks
├── app.py               # Streamlit application
├── prep_functions.py    # Data preprocessing utilities
├── test.py              # Test script
├── requirements.txt    # Python dependencies
├── PredictLol.pdf       # Project report
├── .gitignore           # Git ignore rules
└── README.md            # Project documentation
```

## Getting Started

Clone this repository and open its root directory in a terminal. Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on Linux/macOS:

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

The supplied requirements file includes Windows-specific dependencies; adjustments may be needed on Linux or macOS.

Start the application:

```bash
python -m streamlit run app.py
```

Open [http://localhost:8501](http://localhost:8501) in your browser.

## Using the Application

1. Enter the early-game statistics for the two teams.
2. Select one of the available classification models.
3. Generate a prediction to identify the expected winning team.
4. Review the confidence estimate when supported by the selected model.

## Results and Documentation

The following table summarizes the performance of the six evaluated classification models.

| Model | Accuracy | Precision | Recall | F1-Score |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 72.12% | 71.82% | 72.62% | 72.21% |
| Decision Tree | 72.06% | **73.43%** | 68.97% | 71.13% |
| Random Forest | **72.47%** | 72.51% | 72.21% | **72.36%** |
| Support Vector Machine | 71.66% | 71.56% | 71.70% | 71.63% |
| K-Nearest Neighbors | 70.75% | 70.56% | 70.99% | 70.78% |
| Gaussian Naive Bayes | 71.15% | 71.58% | 69.98% | 70.77% |

Random Forest achieved the highest accuracy and F1-score among the evaluated models.

For the detailed analysis, experimental methodology and model evaluation, refer to the [project report](./PredictLol.pdf) and the [Jupyter notebooks](./notebooks/).

## Limitations

The project focuses on Diamond-tier matches and early-game statistics. Predictions are estimates, not guarantees of the final result. Performance may vary across ranks, patches and gameplay conditions.

## Academic Context

This project was developed by a team of two students as part of their Master's degree studies.

- **University:** University of Salerno (UNISA)
- **Degree:** Master's Degree in Computer Science
- **Course:** Fondamenti di Data Science e Machine Learning

## Disclaimer

This is an independent machine learning project and is not affiliated with or endorsed by Riot Games.
