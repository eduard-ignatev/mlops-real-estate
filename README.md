 ## MLOps Real Estate

![Project Overview](https://i.imgur.com/knkmZRF.png)

This is an end-to-end machine learning project about real estate price prediction with focus on MLOps practices to ensure scalability, maintainability, and continuous improvement. 

###### Data Management:
* Data pipelines automate data retrieval, cleaning, and transformation.
* Data versioning with DVC ensures reproducibility and facilitates rollbacks if necessary.

###### Model Development:
* MLflow tracks experiments, allowing for comparison and analysis of different model iterations.
* This facilitates the selection of the best performing model for deployment.

###### CI/CD Pipeline:
* GitLab CI/CD running on a self-hosted runner automates the test, build, and deployment process.
* A modern linter and formatter Ruff integrated in static tests to ensure consistent code style.

###### Model Serving:
* A FastAPI service provides a performant and scalable API for real-time price predictions.
* The service is containerized using GitLab container registry, enabling easy deployment across different environments.

###### Monitoring:
* Evidently monitors the model performance in real-time, detecting data drift that could impact the accuracy of the predictions.
* Metrics are stored in a Prometheus time-series database for further analysis.
* A Grafana dashboard visualizes these metrics, providing insights into model health.

###### Load Testing:
* Locust simulates production traffic on the model serving API, ensuring it can handle the expected load.

**Note!** While this project demonstrates co-location of MLOps infrastructure and model serving on a single machine for simplicity, real-world deployments would typically involve separate environments for enhanced security, scalability, and maintainability.
 ## Getting Started

To get started with this project, you'll need a virtual server and to set up a GitLab runner. Detailed instructions on setting up the environment, sourcing data, and running the services are provided in the subsequent sections.
 ### Installation

1. Clone the repo
   ```sh
   git clone https://gitlab.com/course6123513/mlops-real-estate.git
   ```
2. Install packages
   ```sh
   pip install -r requirements.txt
   ```
3. Download [real estate data](https://www.kaggle.com/datasets/mrdaniilak/russia-real-estate-20182021) to  
`data/raw/all_v2.csv`
3. Set the following variables in repo settings and .env  
`AWS_ACCESS_KEY_ID`, `AWS_S3_BUCKET`, `AWS_SECRET_ACCESS_KEY`, `GF_SECURITY_ADMIN_PASSWORD`, `GF_USERS_ALLOW_SIGN_UP`, `MLFLOW_S3_ENDPOINT_URL`, `MLFLOW_TRACKING_URI`, `POSTGRES_DB`, `POSTGRES_PASSWORD`, `POSTGRES_USER`
4. Run the CI pipeline to start infrastructure containers

 ## Usage

1. Reproduce model training pipeline
   ```sh
   dvc repro
   ```
2. Select model for serving by alias in  
`src/inference/app.py`

 ## Load Test Demo
 ![Test requests](https://i.imgur.com/0qHHgVc.gif)
 ![Data drift dashboard](https://i.imgur.com/hN4hRXQ.gif)

 ## License

Distributed under the MIT License. See [MIT License](https://opensource.org/licenses/MIT) for more information.
 ## Contact

Eduard Ignatev - [@eduard_visions](https://t.me/eduard_visions) - eduard.ignatev@outlook.com
