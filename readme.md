ML Inference API using FastAPI

A lightweight production-style Machine Learning inference service built using FastAPI.
This API serves predictions from a trained Linear Regression model using pre-saved weights and bias.

📌 Features

REST API built with FastAPI

Input validation using Pydantic

Model artifact loading from JSON

Stateless inference endpoint

Health check endpoint for monitoring

Lightweight and production-ready structure

🧠 Project Overview

This project demonstrates how to:

Train a machine learning model separately.

Extract and store model weights and bias.

Load model artifacts inside a backend service.

Expose a /predict endpoint for real-time inference.

Instead of retraining the model during runtime, the API loads saved parameters from:

weights/weights_LinearRegression.json

This follows real-world ML deployment practices.

🏗 Project Structure
fastapi_project/
│
├── main.py
├── weights/
│   └── weights_LinearRegression.json
├── requirements.txt
└── README.md
📦 Requirements

Python 3.10+
pandas
FastAPI
numpy
Uvicorn

⚙️ Setup Instructions
1️⃣ Create Virtual Environment
python -m venv venv

Activate:

Windows (PowerShell):

venv\Scripts\Activate.ps1

Linux/macOS:

source venv/bin/activate
2️⃣ Install Dependencies
pip install fastapi uvicorn

(Optional)

pip freeze > requirements.txt
3️⃣ Run the Server
uvicorn main:app --reload

Server will start at:

http://127.0.0.1:8000
🌐 API Endpoints
🔹 GET /

Basic root endpoint.

Response:

{
  "Hello": "World"
}
🔹 GET /check

Health check endpoint.

Response:

{
  "status": "ok"
}

Useful for:

Monitoring systems

Load balancers

Kubernetes readiness checks

🔹 POST /predict

Returns prediction from Linear Regression model.

Request Body:

{
  "x1": 10,
  "x2": 5
}

Response:

{
  "prediction": 42.73
}
📊 Model Inference Logic

The prediction is computed using:

y = w1*x1 + w2*x2 + b

Where:

w1, w2 are loaded from JSON (currently trained on the function x1 + 2 * x2)

b is bias

x1, x2 are user inputs

Model parameters are externalized for deployment flexibility.

🔐 Design Principles

Stateless API (no session storage)

Input schema validation

Production-style endpoint structure


🚀 Future Improvements

Add logging

Add request timing metrics

Dockerize the application

Add model versioning

Add batch prediction endpoint

Add authentication

Connect to database

Deploy to cloud (AWS/GCP/Azure)

📚 Learning Outcomes

This project demonstrates:

ML model serving architecture

REST API design

Input validation using Pydantic

Separation of training and inference workflows

Backend integration of ML systems

📄 License

For educational and demonstration purposes.