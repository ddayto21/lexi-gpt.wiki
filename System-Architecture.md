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

