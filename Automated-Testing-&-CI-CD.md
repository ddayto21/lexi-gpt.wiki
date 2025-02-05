## Dependency Management 
For dependency management, I decided to use Poetry for the following reasons:
- Keep dependencies locked and versioned in `poetry.lock`.
- Prevent dependency conflicts in `CI/CD pipelines` and local environments.
- Make builds more reproducible in Dockerized deployments.

### Poetry Setup
To setup poetry, I installed `pipx`, update the PATH variable, and then installed poetry with the following commands:

```bash
brew install pipx
pipx ensurepath
pipx install poetry
```


## Deployment Setup


Install Python 3.10 with Pyenv and use in poetry
```python
pyenv install 3.10.13
pyenv local 3.10.13
```

Verify installation is set to Python 3.10.x

```bash
python --version
```

Once Python 3.10 is installed via Pyenv, set Poetry to use it:

```bash 
poetry env use $(pyenv which python3.10)
```

Regenerate lock file
```bash
poetry lock --no-interaction
```

Reininstall dependencies
```bash
poetry install
```

## Deployment Steps

### Install AWS CLI & CDK

```bash
poetry add awscli aws-sam-cli
```

### Install AWS CLI
```bash
brew install awscli
```
## AWS Credentials
- Go to AWS Console → [AWS IAM Management Console](https://console.aws.amazon.com/iam/home)

Navigate to:
- IAM (Identity and Access Management)
- In the left sidebar, click Users
- Create a new IAM User
Assign the appropriate policies to IAM User:
- AWSLambdaFullAccess
- AmazonAPIGatewayAdministrator
- AmazonEC2ContainerRegistryFullAccess
- IAMFullAccess
- CloudWatchLogsFullAccess


Create a new access key
- Click Security credentials
- Scroll to Access keys
- Select "Create access key"
- Copy both the "Access Key ID" and "Secret Access Key" into the `.env` file


```bash
aws configure
```

### Authenticate Docker with ECR 

Run the following command to log in to AWS Elastic Container Registry (ECR):

```bash
aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin  ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
```


### Create Repository in ECR 
```bash
aws ecr create-repository \
    --repository-name ${ECR_REPOSITORY_NAME} \
    --region ${AWS_REGION}
```
## Build Docker Image 

```bash
docker buildx build \
  --platform linux/amd64 \
  --provenance=false \
  -t ${ECR_REPOSITORY_NAME}:latest \
  --load .
```

### Tag Image With ECR URI
```bash
docker tag ${ECR_REPOSITORY_NAME}:latest \
 ${AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${ECR_REPOSITORY_NAME}:latest
```

#### Push Image to ECR
```bash
docker push ${AWS_ACCOUNT_ID}.dkr.ecr.us-east-2.amazonaws.com/${ECR_REPOSITORY_NAME}:latest
```

### Authenticate Docker to ECS
```bash
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin 312093527157.dkr.ecr.us-east-2.amazonaws.com
```

To run the container, I ran the command:

```bash
docker run -p 8000:8000 backend-app
```

- This mapped container port 8000 to host port 8000

Then, I ensured that Poetry was accessible inside the running container:

```bash
docker run -it backend-app /bin/sh
which poetry  
poetry --version  
```
## Automated Testing & CI/CD

To ensure test coverage, I set up GitHub Actions for continuous integration. This workflow:
- Checks out the source code
- Installs dependencies
- Runs tests using pytest


### CI/CD Workflow
The workflow will create a test environment on a virtual machine, clone the `backend` project, and then install required dependencies, such as Python, Poetry, and necessary libraries to run tests. 
```yaml
name: Backend Tests

on:
  pull_request:
    paths:
      - "backend/**"
    branches:
      - main

jobs:
  test:
    defaults:
      run:
        working-directory: backend

    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: "3.10"

      - name: Install Poetry
        run: |
          curl -sSL https://install.python-poetry.org | python3 -
          echo "$HOME/.local/bin" >> $GITHUB_PATH

      - name: Install dependencies
        run: poetry install --no-interaction --no-ansi

      - name: Run tests
        run: poetry run pytest
```


## Writing Test Coverage

I wrote a `.github/workflows/test.yml` file  defines a job using actions like actions/checkout@v2 and actions/setup-python@v2, installs dependencies, then runs pytest. 

A requirements.txt comes from either pinning your versions (e.g., pip freeze > requirements.txt) or specifying them carefully if you prefer minimal version pins. Pre-commit hooks (for linting, formatting) help catch issues early and make merges cleaner. Using Docker—in conjunction with tests—shows you can manage isolated, reproducible environments, which often stands out for senior roles.

I created a workflow `.github/workflows/test.yml` that checks out code, installs dependencies (e.g., pip install -r requirements.txt), and runs `pytest`. Whenever commits are push to the repository, GitHub Actions should automatically trigger on each push to run my tests.