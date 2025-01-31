## Dependency Management 
For dependency management, I decided to use Poetry for the following reasons:
- Keep dependencies locked and versioned in `poetry.lock`.
- Prevent dependency conflicts in `CI/CD pipelines` and local environments.
- Make builds more reproducible in Dockerized deployments.

To setup poetry, I installed `pipx`, update the PATH variable, and then installed poetry with the following commands:

```bash
brew install pipx
pipx ensurepath
pipx install poetry
```

To initialize Poetry for package management, I ran the command in the project root:

```bash
poetry init
```

I edited the generated `pyproject.toml` file manually, skipping the interactive mode.

Then, I installed dependencies in a Poetry-managed virtual environment:

```bash
poetry install
```

- I referenced `pyproject.toml` and `poetry.lock` in the Dockerfile, running poetry install to ensure the container had all required dependencies, to facilitate CI/CD reproducibility. 

- I kept requirements.txt minimal by specifying only direct dependencies with version ranges to balance stability and flexibility. To properly transition to pyproject.toml, I edited it directly to allow for better version control and managing dependencies with `poetry update` or `poetry lock`.


## Building Docker Image
In order to test the Dockerfile on macOS, I ran the following command: 

```bash
docker build --no-cache -t backend-app .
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