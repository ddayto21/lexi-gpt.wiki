## Requirement Analysis

* A frontend fo user interaction, allowing users to search books using natural language queries.
* A backend service that processes these queries using a large language model (LLM) and retrieves book data from the OpenLibrary API.
* A focus on delivering a solution with:
* Responsiveness: Low latency (1-3 seconds).
* User Experience: Intuitive UI and seamless interaction.
* Scalability: Handle large traffic and LLM calls efficiently.
* Clean Code and Modularity: Adhering to SOLID principles.

## Frontend 
Technology Stack: React.js for a dynamic and responsive UI.

### Features
* A search bar for natural language queries.
* Display results (titles, authors, summaries) formatted in a user-friendly layout.
* Handle edge cases: Loading indicators, error messages, and “no results” scenarios.
* Accessibility features: Keyboard navigation, responsive design, and optional speech-to-text integration.

## Backend 
Python with FastAPI

Features:
* Query Processing Module: Use an LLM (e.g., OpenAI GPT) to enhance and structure user queries.
* Book Retrieval Module: Fetch book data from the OpenLibrary API based on processed queries.
* Result Enhancement Module: Use the LLM to format book descriptions in natural language.
* Input Moderation: Implement profanity filtering to ensure appropriate usage.

## Deployment
- AWS Amplify: hosts the frontend (React) application.
- CI/CD Integration: GitHub Actions Runner. Configured workflows that trigger on each pull request to the  main branch, tests source code and (on passing tests) deploys to Amplify (frontend) and the backend service (Lambda/ECS). 

## Hosting
- AWS Lambda: Hosts the containerized backend application.
- API Gateway: Exposes REST endpoints (/search-books) and routes requests to Lambda.
- AWS ECR (Elastic Container Registry): Stores the container image before deploying to Lambda.


### Hosting Options
### Option 1: Serverless (AWS Lambda + API Gateway)

Pros
- Deployment speed: This setup would only require downloading the source code -or- container image, then uploading via CLI or CI/CD pipeline.
- Generous free tier: Lambda’s free tier often covers small or demo projects, so we could run quite a few invocations at no cost.
- Pay-per-invocation: Ideal for low-traffic or spiky workloads. Only pay when functions are invoked, so idle time is essentially free.
- Minimal operational overhead: No server provisioning or OS patching. AWS manages the runtime environment and scaling automatically.
- Easy to integrate with other AWS services: Lambda natively integrates with services like S3, DynamoDB, and CloudWatch, making event-driven architectures straightforward.

Cons
- Cold start latency: The first invocation after a period of inactivity can be slower, which might be noticeable for user-facing endpoints.
- Limited runtime environment: While we would be able to use container images for Lambda, there are still constrained by Lambda’s size and execution time limits (15 minutes).
- Debugging complexity: Running and debugging a serverless function locally can be more complicated than a traditional container environment.
- Statefulness limitations: Lambda is stateless by design, which means we can't rely on local disk state or memory across invocations.
- Vendor lock-in: Heavily reliant on AWS-specific tooling (e.g. API Gateway, Lambda layers).

### Option 2: AWS ECS (Fargate)

Pros 
- Containerized approach: Using simple Docker workflows, deployment be simple - push the container, and Fargate runs it without needing to provision or manage servers.
- Greater control of runtime: We decide the container operating system, installed libraries, and dependencies. There are fewer limitations than Lambda.
- More straightforward debugging: We can replicate the container environment locally, making debugging consistent between dev and prod.
- Long-running tasks: Fargate has no hard execution time limit, so it works well for services needing persistent processes or jobs exceeding 15 minutes.
- Scalability: Auto-scaling options for containers, letting us handle larger and more consistent traffic.

Cons
- Cost with consistent traffic:  If our service runs constantly, Fargate fees can be higher than Lambda for low-volume workloads. This means we would be paying for each running container, even if idle.
- More setup complexity: ECS tasks, services, and networking can be more involved than a straightforward Lambda function. We would also need an ALB or API Gateway to expose services.
- No inherent free tier at scale: While there may be promotional free tiers, Fargate generally has fewer freebies than Lambda when it comes to large usage.
- Infrastructure considerations: We would still have to manage ECS services, tasks, IAM roles, and possibly an ALB for stable endpoints—slightly more moving parts than serverless.
- Potential vendor lock-in: Similar to Lambda, but we could more easily migrate containers to other container orchestration platforms (e.g., Kubernetes) if desired.

## Setting up the virtual environment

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