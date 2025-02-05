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
