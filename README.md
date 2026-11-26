# ShopFlow – DevOps-Enabled E-Commerce Application

ShopFlow is a lightweight e-commerce web application built with Flask and Supabase, supported by a DevOps pipeline for containerization, code quality analysis, and Kubernetes deployment.

The application allows users to browse products, manage a shopping cart, complete checkout, and view their order history. Its deployment infrastructure uses Docker, Jenkins, SonarQube, and Kubernetes to demonstrate an automated application delivery workflow.

## Features

### E-Commerce Application
- Browse products retrieved from Supabase.
- View product details and pricing.
- Add products to the shopping cart.
- Increase, decrease, and remove cart items.
- Calculate item subtotals and cart totals.
- Complete checkout and generate order confirmations.
- View recent order history.

### DevOps and Deployment
- Docker-based application containerization.
- Jenkins pipeline for CI/CD automation.
- SonarQube integration for static code analysis.
- Kubernetes deployment with two application replicas.
- Kubernetes NodePort service for external access.
- Kubernetes Secrets for Supabase configuration.
- Liveness and readiness probes using a health-check endpoint.
- Persistent storage configuration for Jenkins.

## Technology Stack

| Category | Technologies |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, Jinja2 Templates |
| Database | Supabase PostgreSQL |
| Containerization | Docker |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Orchestration | Kubernetes |
| Configuration | YAML, Environment Variables |
| Python Dependencies | Flask, Supabase Python Client, python-dotenv, Gunicorn |

## Architecture Overview

The application follows a containerized deployment architecture.

1. Developers push code to the Git repository.
2. Jenkins executes the configured pipeline.
3. SonarQube performs static code analysis.
4. Docker builds the application image.
5. Jenkins applies Kubernetes deployment and service manifests.
6. Kubernetes manages two ShopFlow application replicas.
7. The application communicates with Supabase to retrieve product information.

### CI/CD Pipeline

The Jenkins pipeline defined in `Jenkinsfile` contains five stages:

| Stage | Description |
|---|---|
| 1. Clone Check | Checks the workspace contents. |
| 2. SonarQube Analysis | Runs static code analysis using SonarQube Scanner. |
| 3. Docker Check | Verifies Docker availability on the Jenkins agent. |
| 4. Build Docker Image | Builds the ShopFlow Docker image. |
| 5. Deploy to Kubernetes | Applies Kubernetes deployment and service manifests. |

## Project Structure

```text
ShopFlow/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   ├── templates/
│   │   ├── base.html
│   │   ├── index.html
│   │   ├── products.html
│   │   ├── cart.html
│   │   ├── checkout.html
│   │   └── orders.html
│   │
│   └── static/
│       ├── css/
│       │   └── shopflow.css
│       └── images/
│
├── k8s/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── secret.yaml
│   ├── jenkins-admin.yaml
│   ├── jenkins-pvc.yaml
│   ├── jenkins-rbac.yaml
│   └── jenkins-service.yaml
│
├── Dockerfile
├── Dockerfile.jenkins
├── Jenkinsfile
├── jenkins-deployment.yaml
├── sonar-project.properties
├── ARCHITECTURE.md
├── FLOW_DIAGRAMS.md
├── QUICK_REFERENCE.md
└── README.md
```

## Getting Started – Local Setup

### Prerequisites

Install the following tools:

- Python 3.9+
- pip
- Git
- Docker (optional for local container execution)
- A Supabase project with a `products` table

### 1. Clone the Repository

```bash
git clone https://github.com/Samiksha0602/ShopFlow.git

cd ShopFlow
```

### 2. Configure Environment Variables

Navigate to the application directory:

```bash
cd app
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file inside the `app/` directory:

```env
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_api_key
```

Use your own Supabase project credentials. Never commit `.env` files or credentials to GitHub.

### 3. Run the Application

```bash
python app.py
```

Open the application:

**http://localhost:5001**

Health-check endpoint:

**http://localhost:5001/health**

Expected response:

```json
{
  "status": "running"
}
```

## Docker Setup

The application Dockerfile uses `python:3.9-slim` as its base image.

### Build the Docker Image

Run from the project root:

```bash
docker build -t shopflow:latest .
```

### Run the Container

```bash
docker run -d \
  --name shopflow \
  -p 5001:5001 \
  --env-file app/.env \
  shopflow:latest
```

Check running containers:

```bash
docker ps
```

Access the application at:

**http://localhost:5001**

## Kubernetes Deployment

The Kubernetes configuration is available in the `k8s/` directory.

### Application Deployment

The ShopFlow deployment is configured with:

| Configuration | Value |
|---|---|
| Deployment Name | shopflow |
| Replicas | 2 |
| Container Port | 5001 |
| Docker Image | shopflow:latest |
| Service Type | NodePort |
| Service Port | 80 |
| Target Port | 5001 |
| NodePort | 30007 |

### Configure Kubernetes Secrets

Create the application secret using your own credentials:

```bash
kubectl create secret generic shopflow-secret \
  --from-literal=SUPABASE_URL="your_supabase_project_url" \
  --from-literal=SUPABASE_KEY="your_supabase_api_key"
```

### Apply Kubernetes Manifests

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Check deployment status:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

Access the application through the Kubernetes node IP and configured NodePort:

```text
http://<NODE-IP>:30007
```

The Docker image must be available to the Kubernetes nodes. For local clusters, load the image into the cluster before deployment. For remote clusters, push it to a container registry and update the deployment image reference.

## Jenkins CI/CD Setup

The project includes Jenkins configuration for automating the build and deployment process.

### Jenkins Components

- `Jenkinsfile` – Defines the five-stage CI/CD pipeline.
- `Dockerfile.jenkins` – Builds a custom Jenkins image with Docker and kubectl.
- `jenkins-deployment.yaml` – Defines the Jenkins Kubernetes deployment.
- `k8s/jenkins-service.yaml` – Exposes Jenkins through a NodePort service.
- `k8s/jenkins-pvc.yaml` – Provides persistent storage for Jenkins.
- `k8s/jenkins-rbac.yaml` – Configures Kubernetes permissions for Jenkins.

### Pipeline Prerequisites

Configure the following in your Jenkins environment:

- Docker available to the Jenkins agent.
- Kubernetes cluster access and a configured kubectl context.
- SonarQube server configured in Jenkins.
- SonarQube Scanner tool configured as `sonar-scanner`.
- SonarQube credential configured with ID `sonarqube-token`.
- SonarQube server configured with the name `sonarqube`.
- Appropriate Kubernetes permissions for deployment.

Once configured, create a Jenkins Pipeline job pointing to the repository and its `Jenkinsfile`.

**Important:** The current Jenkinsfile builds an image tagged `shopflow-test`, while the Kubernetes deployment references `shopflow:latest`. Make sure the build and deployment image tags match before running the deployment stage.

## Application Routes

| Route | Description |
|---|---|
| `/` | Home page |
| `/products` | Displays available products |
| `/add-to-cart/<product_id>` | Adds a product to the cart |
| `/decrease/<product_id>` | Decreases product quantity |
| `/remove/<product_id>` | Removes a product from the cart |
| `/cart` | Displays cart items and total |
| `/checkout` | Completes checkout |
| `/orders` | Displays order history |
| `/health` | Application health check |

## Data Management

ShopFlow uses Supabase as its external PostgreSQL database.

- Product information is retrieved from the `products` table.
- Shopping cart information is maintained using Flask sessions.
- Order history is maintained in the user's session.
- The application retains up to 25 recent orders per session.

**Note:** Cart and order history are session-based in the current implementation; they are not persisted as orders in the Supabase database.


*ShopFlow – Building, Containerizing, and Deploying an E-Commerce Application with DevOps Practices.*
