# Titanic Survival Prediction API

A machine learning API that predicts passenger survival on the Titanic using a Random Forest classifier.

## Project Overview

This project includes:

- a training pipeline to clean data, engineer features, and train a model
- saved model artifacts for deployment
- a FastAPI application for serving predictions
- a Dockerized API image published to DockerHub

## DockerHub Image

`ozvaldorj4552/titanic-survival-api`

## Quick Start

Pull the latest image:

```bash
docker pull ozvaldorj4552/titanic-survival-api:latest

---------------------------------

Run the container locally:

docker run -p 8000:8000 ozvaldorj4552/titanic-survival-api:latest

Open the API documentation in your browser:

http://localhost:8000/docs
---------------------------------------

Example Prediction Request
curl -X POST "http://localhost:8000/predict" \
     -H "Content-Type: application/json" \
     -d '{
       "Pclass": 1,
       "Sex": "female",
       "Age": 30.0,
       "SibSp": 0,
       "Parch": 0,
       "Fare": 50.0,
       "Embarked": "S"
     }'
Example Response
{
  "survived": 1,
  "survival_probability": 0.95,
  "prediction_confidence": "High",
  "passenger_profile": {
    "class": "Class 1",
    "gender": "female",
    "age_group": "Adult",
    "family_size": 1,
    "traveling_alone": true,
    "fare_level": "High",
    "embarkation_port": "Southampton"
  }
}
-----------------------------------------

Model Performance

Model: Random Forest Classifier

Accuracy: 0.8156

Dataset: Titanic passenger dataset

Main Features Used

Pclass

Sex

Age

SibSp

Parch

Fare

Embarked

FamilySize

IsAlone

Title

AgeGroup

FareGroup

API Endpoints

GET / — health check

POST /predict — predict survival for one passenger

POST /predict-batch — predict survival for multiple passengers

GET /model-info — view model metadata

----------------------------------------------

Input Parameters
Parameter	Type	Description	Example
Pclass	int	Passenger class (1, 2, or 3)	1
Sex	str	Passenger sex (male, female)	female
Age	float	Passenger age	30.0
SibSp	int	Number of siblings/spouses aboard	0
Parch	int	Number of parents/children aboard	0
Fare	float	Ticket fare	50.0
Embarked	str	Port of embarkation (S, C, Q)	S

-------------------------------------------

titanic-ml-project/
├── training/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── train_model.py
│   ├── data/
│   │   └── titanic.csv
│   └── models/
├── serving/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── app.py
│   └── models/
└── README.md

------------------------------------------

Local Development
Training
cd training
docker build -t titanic-training .
docker run --name titanic-trainer -p 8888:8888 -v "$(pwd):/home/jovyan/work" titanic-training

To run the training script inside the container:

docker exec -it titanic-trainer python train_model.py
Serving
cd serving
docker build -t titanic-survival-api .
docker run --name titanic-api -p 8000:8000 titanic-survival-api
Notes

This project was built for educational purposes as part of a machine learning and Docker deployment workflow.


After you paste it:
1. save `README.md`
2. preview it with **Ctrl+Shift+V**
3. commit and push:

```bash
git add README.md
git commit -m "Add complete project README"
git push