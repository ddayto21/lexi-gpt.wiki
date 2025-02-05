## Overview

The **Book Search Application** is live and accessible at [https://main.d2hvd5sv2imel0.amplifyapp.com/](https://main.d2hvd5sv2imel0.amplifyapp.com/). This guide walks us through the prerequisites and steps I have taken to configure **AWS Amplify** for deployment. 

---

## Prerequisites

Before starting the deployment process, there are a couple of things we need to check off the list:
- Ensure the app passes lint tests with `yarn run lint`
- Create an optimized build with `yarn run build`

## Configure AWS Amplify
- Navigate to the [AWS Amplify Console](https://us-east-2.signin.aws.amazon.com)
- Press the "create new application" button, and sign in with valid AWS credentials.
- Press the "Create New Application" button to start the process.
- Select `GitHub` as the source code provider.
- Choose the `book-search-web-app` repository from GitHub account and select the `main` branch for deployment.
- Since the frontend application is part of a monorepo, we will need to specify the root directory. Set the the root directory to `frontend` to ensure Amplify knows where to find the source code.
- Press "Next" button to proceed. Amplify will take care of the rest of the process, from building the app to deploying it to the cloud.