# Choosing the Right Hosting Solution

## The Challenge at Hand

Building a **REST API** that integrates with the **OpenLibrary Web Service** and a **Large Language Model (LLM)** is more complicated than it seems on the surface. The API needs to be fast, scalable, and cost-effective, all while delivering a seamless user experience. To meet these demands, we evaluated two hosting options: **AWS Lambda (Serverless)** and **AWS ECS (Fargate)**. Here’s how we navigated the tradeoffs to arrive at the best solution.

---

## What Does the API Need?

Before diving into the hosting options, it’s important to understand the core requirements of the **Book Search REST API**:

- **Low Latency**: Users expect quick responses. The API must deliver results within **1-3 seconds** to keep the experience smooth and engaging.
- **Natural Language Processing (NLP)**: The API integrates an LLM to understand user queries and generate natural language responses. This adds complexity but also enhances functionality.
- **Scalability**: The system must handle varying traffic loads, from quiet periods to sudden spikes in usage.
- **Cost Efficiency**: Especially for low-traffic or demo scenarios, the solution should be budget-friendly.
- **Ease of Deployment**: A straightforward deployment process is crucial for rapid development and iteration.
- **Operational Simplicity**: With a tight timeline, we need a solution that minimizes operational overhead.

---

## The Contenders: AWS Lambda vs. AWS ECS (Fargate)

### AWS Lambda: The Serverless Option

#### Why It’s Appealing
- **Deployment Speed**:  
  Lambda makes deployment a breeze. Upload your code or container image via a CLI or CI/CD pipeline, and you’re good to go. It’s perfect for teams that need to move fast or experiment with new ideas.

- **Generous Free Tier**:  
  For small projects or demos, Lambda’s free tier is a lifesaver. It allows developers to test and deploy without worrying about costs.

- **Pay-Per-Invocation Pricing**:  
  Lambda charges you only when your function runs. For applications with unpredictable or spiky traffic, this can be incredibly cost-effective. Idle time? No charge.

- **Minimal Operational Overhead**:  
  AWS takes care of the infrastructure—runtime management, scaling, and maintenance. No need to provision servers or patch operating systems. It’s a hands-off approach that lets developers focus on coding.

- **Integration with AWS Services**:  
  Lambda integrates seamlessly with other AWS services like **S3**, **DynamoDB**, and **CloudWatch**. This makes it a natural fit for event-driven architectures. Plus, pairing it with **API Gateway** to expose endpoints is straightforward.

#### Where It Falls Short
- **Cold Start Latency**:  
  The first request after a period of inactivity can experience a delay, known as a cold start. For user-facing APIs, this could mean breaching the **1-3 second response time** requirement.

- **Runtime Limitations**:  
  Lambda functions are capped at 15 minutes of execution time and have memory/storage limits. This can be a dealbreaker for tasks that require long-running processes or complex computations.

- **Debugging Complexity**:  
  Debugging serverless functions can be tricky. Replicating the runtime environment locally isn’t always straightforward, and visibility into the system is limited.

- **Statelessness**:  
  Lambda functions are stateless by design. If your application needs to maintain state across invocations, you’ll need to manage it externally—say, using DynamoDB. This adds complexity.

- **Vendor Lock-In**:  
  Relying heavily on AWS-specific tools like API Gateway and Lambda layers can make it harder to migrate to another platform down the line.

---

### AWS ECS (Fargate): The Containerized Approach

#### Why It’s a Strong Contender
- **Containerized Approach**:  
  Fargate leverages Docker, ensuring consistent environments from development to production. Push your container image, and Fargate handles the rest. It’s a streamlined process that simplifies deployment.

- **Greater Control Over Runtime**:  
  With Fargate, you have full control over the container’s operating system, libraries, and dependencies. There are no runtime limitations, making it ideal for long-running tasks or complex processing.

- **Easier Debugging**:  
  Containers can be replicated locally, making debugging a breeze. This consistency between development and production environments reduces headaches and speeds up troubleshooting.

- **Long-Running Tasks**:  
  Unlike Lambda, Fargate has no execution time limits. This makes it a strong contender for applications that require persistent processes or tasks that exceed 15 minutes.

- **Scalability**:  
  Fargate’s auto-scaling capabilities ensure that your application can handle growing traffic loads with ease. It’s a solid choice for projects with predictable or steadily increasing usage.

#### Where It Falls Short
- **Cost with Consistent Traffic**:  
  Fargate charges for running containers, even when they’re idle. For applications with consistent traffic, this can be more expensive than Lambda’s pay-per-invocation model.

- **Setup Complexity**:  
  Fargate requires more upfront configuration—ECS tasks, services, networking, and possibly an Application Load Balancer (ALB) or API Gateway. It’s a more involved setup compared to serverless.

- **Limited Free Tier**:  
  While Fargate does offer some free-tier benefits, they’re not as generous as Lambda’s, especially at scale.

- **Infrastructure Management**:  
  With Fargate, you’re responsible for managing ECS services, tasks, IAM roles, and networking. This adds operational overhead compared to the hands-off nature of serverless.

- **Vendor Lock-In**:  
  While containers can technically be migrated to other platforms like Kubernetes, the overall setup is still tied to AWS services, which could limit flexibility in the long run.

---

## The Verdict: Why Fargate Wins

After weighing the pros and cons, **AWS ECS (Fargate)** emerges as the better choice for the **Book Search REST API**. Here’s why:

- **Low Latency**: Fargate avoids cold starts, ensuring consistent response times within the **1-3 second** window. This is critical for delivering a smooth user experience.
- **Scalability**: Fargate’s auto-scaling capabilities make it well-suited for handling both spiky and consistent traffic.
- **Runtime Flexibility**: With no execution time limits, Fargate is ideal for complex tasks like integrating an LLM and generating natural language responses.
- **Debugging**: The ability to replicate the environment locally makes debugging and testing far more straightforward.

While **AWS Lambda** has its merits—particularly its cost-effectiveness for low-traffic workloads—its limitations around cold starts and runtime constraints make it a less ideal fit for this project. Fargate strikes the right balance of control, scalability, and performance, ensuring the API can meet its technical and operational goals without compromise.

---

## Setup Virtual Environment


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