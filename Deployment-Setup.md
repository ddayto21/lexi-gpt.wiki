# Hosting Options

## Introduction
This document outlines the tradeoff analysis conducted to determine the best hosting option for the **Book Search REST API**, which integrates with the **OpenLibrary Web Service** and a **Large Language Model (LLM)**. The analysis evaluates two primary hosting options: **AWS Lambda (Serverless)** and **AWS ECS (Fargate)**. The goal is to select a hosting solution that aligns with the project's technical requirements, scalability needs, and operational constraints.

---

## System Requirements
The **Book Search REST API** has the following key requirements:
- **Low Latency**: The API must respond within **1-3 seconds** to ensure a smooth user experience.
- **Natural Language Processing (NLP)**: Integration with an LLM for query understanding and response generation.
- **Scalability**: The system must handle varying traffic loads, from low to moderate usage.
- **Cost Efficiency**: The solution should be cost-effective, especially for low-traffic or demo scenarios.
- **Ease of Deployment**: The hosting solution should allow for quick and straightforward deployment.
- **Operational Simplicity**: Minimal operational overhead is preferred, given the project's scope and timeline.

---

## Service Hosting

After carefully weighing the options, **AWS ECS (Fargate)** emerges as the clear choice for hosting the **Book Search REST API**. Here’s why it stands out:

- **Low Latency**: Fargate sidesteps the issue of cold starts, ensuring that response times remain consistently within the **1-3 second** window. This is critical for delivering a smooth, responsive experience to users.
- **Scalability**: With its robust auto-scaling capabilities, Fargate is well-equipped to handle fluctuations in traffic, whether it’s a sudden spike or steady growth over time.
- **Runtime Flexibility**: Unlike serverless options, Fargate imposes no hard limits on execution time. This makes it ideal for handling complex tasks, such as integrating a large language model (LLM) and generating natural language responses.
- **Debugging**: Fargate’s containerized approach allows developers to replicate the environment locally, making debugging and testing far more straightforward and efficient.

That said, **AWS Lambda** isn’t without its merits. Its pay-per-invocation model and minimal operational overhead make it an attractive option for certain use cases. However, its limitations—particularly around cold start latency and runtime constraints—make it a less ideal fit for this project. Fargate, on the other hand, strikes the right balance of control, scalability, and performance, ensuring the API can meet its technical and operational goals without compromise.

In short, while Lambda might shine in other scenarios, Fargate is the better choice here. It’s the kind of solution that not only meets the demands of today but also sets the stage for future growth and innovation.
## Setting up the virtual environment

--- 

## Hosting Options

### Option 1: Serverless (AWS Lambda + API Gateway)

#### Pros
- **Deployment Speed**:
  - Deployment involves uploading the source code or container image via CLI or CI/CD pipeline, making it quick and straightforward.
  - Ideal for rapid prototyping and iterative development.

- **Generous Free Tier**:
  - AWS Lambda offers a free tier that supports small or demo projects, allowing for cost-free development and testing.

- **Pay-Per-Invocation Pricing**:
  - Cost-effective for low-traffic or spiky workloads, as charges are incurred only when the function is invoked.
  - Idle time incurs no costs, making it suitable for intermittent usage patterns.

- **Minimal Operational Overhead**:
  - AWS manages the runtime environment, scaling, and infrastructure, reducing the need for manual intervention.
  - No server provisioning or OS patching is required.

- **Integration with AWS Services**:
  - Native integration with services like **S3**, **DynamoDB**, and **CloudWatch** simplifies event-driven architectures.
  - Seamless integration with **API Gateway** for exposing endpoints.

#### Cons
- **Cold Start Latency**:
  - The first invocation after a period of inactivity can experience latency, which may impact user-facing endpoints.
  - This could be problematic for maintaining the **1-3 second response time** requirement.

- **Runtime Limitations**:
  - Lambda functions are constrained by execution time limits (15 minutes) and memory/storage limits.
  - This may restrict long-running tasks or complex processing.

- **Debugging Complexity**:
  - Debugging serverless functions locally can be more challenging compared to traditional containerized environments.
  - Limited visibility into the runtime environment.

- **Statelessness**:
  - Lambda functions are stateless, meaning they cannot rely on local disk or memory state across invocations.
  - Additional effort is required to manage state externally (e.g., using DynamoDB).

- **Vendor Lock-In**:
  - Heavy reliance on AWS-specific tooling (e.g., API Gateway, Lambda layers) may limit portability.

---

### Option 2: AWS ECS (Fargate)

#### Pros
- **Containerized Approach**:
  - Uses Docker workflows, allowing for consistent environments between development and production.
  - Simplifies deployment by pushing container images to ECR and letting Fargate handle the rest.

- **Greater Control Over Runtime**:
  - Full control over the container's operating system, libraries, and dependencies.
  - No runtime limitations, making it suitable for long-running tasks or complex processing.

- **Easier Debugging**:
  - Containers can be replicated locally, making debugging consistent across environments.
  - Better visibility into the runtime environment compared to Lambda.

- **Long-Running Tasks**:
  - No execution time limits, making it ideal for services requiring persistent processes or tasks exceeding 15 minutes.

- **Scalability**:
  - Auto-scaling options for containers allow handling of larger and more consistent traffic loads.
  - Suitable for applications with predictable or growing usage patterns.

#### Cons
- **Cost with Consistent Traffic**:
  - Fargate charges for running containers, even during idle periods, which can be more expensive than Lambda for low-volume workloads.
  - Less cost-effective for spiky or intermittent traffic patterns.

- **Setup Complexity**:
  - Requires configuration of ECS tasks, services, networking, and possibly an Application Load Balancer (ALB) or API Gateway.
  - More moving parts compared to serverless, increasing setup and maintenance complexity.

- **Limited Free Tier**:
  - Fargate has fewer free-tier benefits compared to Lambda, especially at scale.

- **Infrastructure Management**:
  - Requires management of ECS services, tasks, IAM roles, and networking, adding operational overhead.
  - More responsibility for infrastructure compared to serverless.

- **Vendor Lock-In**:
  - While containers can be migrated to other platforms (e.g., Kubernetes), the overall setup is still tied to AWS services.

---

## Tradeoff Analysis

### Key Considerations
1. **Latency**:
   - **Lambda**: Cold starts may introduce latency, potentially violating the **1-3 second response time** requirement.
   - **Fargate**: No cold starts, ensuring consistent low-latency responses.

2. **Scalability**:
   - **Lambda**: Automatically scales with traffic but may struggle with long-running tasks.
   - **Fargate**: Better suited for consistent or growing traffic, with no execution time limits.

3. **Cost**:
   - **Lambda**: Cost-effective for low-traffic or spiky workloads due to pay-per-invocation pricing.
   - **Fargate**: More expensive for consistent traffic but offers greater flexibility and control.

4. **Operational Overhead**:
   - **Lambda**: Minimal operational overhead, as AWS manages the runtime environment.
   - **Fargate**: Requires more setup and management, including ECS tasks, services, and networking.

5. **Debugging and Development**:
   - **Lambda**: Debugging can be more challenging, especially for complex workflows.
   - **Fargate**: Easier to replicate the environment locally, simplifying debugging and development.

---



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