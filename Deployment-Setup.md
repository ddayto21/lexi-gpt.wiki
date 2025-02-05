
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

Install AWS CLI & CDK

```bash
poetry add awscli aws-sam-cli
```


Install AWS CLI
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

## Building Lambda Container
AWS Lambda only supports linux/amd64, so we must build the image with this platform:


Since the custom Dockerfile is named `Dockerfile.lambda`, use:
```bash
docker buildx build --platform linux/amd64 --output=type=docker -t backend-lambda -f Dockerfile.lambda .
```

- Run the following command to log in to AWS Elastic Container Registry (ECR):
```bash
aws ecr get-login-password --region <aws-region> | docker login --username AWS --password-stdin <aws-account-id>.dkr.ecr.<aws-region>.amazonaws.com
```

Create an AWS ECR Repository
```bash
aws ecr create-repository --repository-name backend-lambda
```

#### Tag docker image to match repositoy

First, tag the Docker image to match the AWS ECR repository:
```bash
docker tag backend-lambda:latest <aws-account-id>.dkr.ecr.<aws-region>.amazonaws.com/backend-lambda:latest
```

#### Push image to ECR
Then, push the image to ECR:
```bash
docker push <aws-account-id>.dkr.ecr.<aws-region>.amazonaws.com/backend-lambda:latest
```

#### Deploy image to AWS Lambda
Once the image is pushed to ECR, deploy it to AWS Lambda:

```bash
aws lambda create-function \
  --function-name backend-lambda \
  --package-type Image \
  --code ImageUri=<aws-account-id>.dkr.ecr.<aws-region>.amazonaws.com/backend-lambda:latest \
  --role arn:aws:iam::<aws-account-id>:role/<lambda-execution-role>
```