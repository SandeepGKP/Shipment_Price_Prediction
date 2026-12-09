<div align="center">

# Shipment Price Prediction

**An end-to-end machine learning application for predicting sculpture shipment costs.**

<br>

[![Python](https://img.shields.io/badge/Python-3.8-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/)
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![XGBoost](https://img.shields.io/badge/XGBoost-FF6600?style=for-the-badge&logo=xgboost&logoColor=white)](https://xgboost.readthedocs.io/)
[![PyMongo](https://img.shields.io/badge/PyMongo-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/docs/languages/python/pymongo-driver/)

<br>

</div>

## About the Project

Shipment Price Prediction is a machine learning web application that estimates the shipment cost of a sculpture using details such as dimensions, weight, material, shipment type, delivery route, and customer information.

The application includes a complete ML workflow: data ingestion from MongoDB, train-test ingestion and validation, feature transformation, model training, prediction, Docker packaging, and AWS deployment automation.

## Tools and Technologies

| Category | Technology |
|---|---|
| Language | Python 3.8+ |
| Web Framework | FastAPI, Uvicorn |
| Frontend | HTML, CSS, Bootstrap, Jinja2 |
| Database | MongoDB and PyMongo |
| ML and Data | Pandas, NumPy, Scikit-learn, XGBoost, Category Encoders |
| Validation | Evidently |
| Cloud Storage | AWS S3 |
| Containerization | Docker |
| Container Registry | Amazon ECR |
| CI/CD | GitHub Actions |

## Features

- Web form for entering shipment details
- Real-time shipment cost prediction
- MongoDB-based data ingestion
- Automated train-test split
- Data drift validation
- Feature transformation pipeline
- Trained model persistence
- REST-style prediction and training endpoints
- Docker support
- GitHub Actions workflow for AWS ECR build and deployment

## Project Structure

```text
Shipment_Price_Prediction/
├── app.py                         # FastAPI application and routes
├── artifacts/                     # Generated pipeline artifacts
├── config/                        # Model and schema configuration
├── notebooks/                     # EDA, feature engineering and MongoDB setup
├── shipment/
│   ├── components/                # Ingestion, validation, transformation and training
│   ├── configuration/             # MongoDB and S3 operations
│   ├── constant/                  # Project constants and environment settings
│   ├── entity/                    # Artifact and configuration entities
│   ├── pipeline/                  # Training pipeline orchestration
│   └── utils/                     # Shared utility functions
├── static/css/                    # Application stylesheet
├── templates/                     # Jinja2 HTML templates
├── .github/workflows/main.yaml    # CI/CD workflow
├── Dockerfile
├── requirements.txt
└── setup.py
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/REPOSITORY_NAME.git
cd REPOSITORY_NAME
```

### 2. Create a Virtual Environment

```powershell
python -m venv venv
venv\Scripts\activate
```

For Linux or macOS:

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

The `pip install -e .` command is optional if the local `shipment` package is already available in the project environment.

### 4. Configure Environment Variables

Create a `.env` file in the project root. Do not commit this file or add real credentials to source code or notebooks.

```env
MONGO_DB_URL=mongodb+srv://<username>:<password>@<cluster-host>/<database>?retryWrites=true&w=majority
```

Set the variable directly in a PowerShell terminal:

```powershell
$env:MONGO_DB_URL="mongodb+srv://<username>:<password>@<cluster-host>/<database>?retryWrites=true&w=majority"
```

Or in Linux or macOS:

```bash
export MONGO_DB_URL="mongodb+srv://<username>:<password>@<cluster-host>/<database>?retryWrites=true&w=majority"
```

The database name configured in the project is `shipmentdata`, and the collection name is `ship`.

GitHub Actions deployment credentials are separate repository secrets. Do not place AWS credentials in `.env`:

```text
AWS_ACCESS_KEY_ID=<your-aws-access-key-id>
AWS_SECRET_ACCESS_KEY=<your-aws-secret-access-key>
AWS_REGION=<your-aws-region>
AWS_ECR_LOGIN_URI=<your-ecr-registry-uri>
ECR_REPOSITORY_NAME=<your-ecr-repository-name>
MONGO_DB_URL=<your-mongodb-connection-string>
```

### 5. Run the Application

From the project directory:

```powershell
python app.py
```

Open:

```text
http://localhost:8080/predict
```

## Application Routes

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/predict` | Display the shipment cost prediction form |
| `POST` | `/predict` | Accept shipment details and return a predicted cost |
| `GET` | `/train` | Run the complete training pipeline |
| `GET` | `/docs` | Open the automatic FastAPI Swagger documentation |

## Training the Model

Training can be started from the browser:

```text
http://localhost:8080/train
```

Or run the pipeline directly from Python:

```python
from shipment.pipeline.training_pipeline import TrainPipeline

TrainPipeline().run_pipeline()
```

The pipeline creates timestamped output folders under `artifacts/`. These generated folders include data ingestion, validation, transformation, and model training outputs.

## Docker Setup

Build the Docker image:

```bash
docker build -t shipment-price-prediction .
```

Run the container:

```bash
docker run -d -p 8080:8080 --name shipment \
  -e MONGO_DB_URL="mongodb+srv://<username>:<password>@<cluster-host>/<database>?retryWrites=true&w=majority" \
  shipment-price-prediction
```

Open:

```text
http://localhost:8080/predict
```

## AWS and GitHub Actions Deployment

The workflow in `.github/workflows/main.yaml` performs:

1. Repository checkout
2. Docker image build
3. AWS credential configuration
4. Push to Amazon ECR
5. Deployment from a self-hosted GitHub Actions runner

Add these repository secrets under:

```text
GitHub Repository > Settings > Secrets and variables > Actions
```

| Secret Name | Description |
|---|---|
| `AWS_ACCESS_KEY_ID` | AWS IAM access key |
| `AWS_SECRET_ACCESS_KEY` | AWS IAM secret key |
| `AWS_REGION` | AWS region, for example `ap-south-1` |
| `MONGO_DB_URL` | MongoDB Atlas connection string |
| `AWS_ECR_LOGIN_URI` | Amazon ECR registry URI |
| `ECR_REPOSITORY_NAME` | Amazon ECR repository name |

The workflow runs when changes are pushed to the `main` branch. Deployment requires Docker and a configured self-hosted runner on the target machine.

## Generated Artifacts

The `artifacts/` directory is generated automatically by the training pipeline and should not normally be committed to Git. Model and data artifacts can be recreated by running the pipeline.

Add the following entry to `.gitignore` if it is not already present:

```gitignore
artifacts/
.env
venv/
.ipynb_checkpoints/
```

## Security

- Never commit database passwords or AWS secret keys.
- Use environment variables for local development.
- Use GitHub Actions secrets for deployment credentials.
- Rotate credentials immediately if they have been exposed in source code or Git history.

 