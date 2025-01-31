## Exploring the Open Library API

I started off by diving into the [OpenLibrary documentation](https://openlibrary.org/developers/api) to understand each of their services and how they worked.

Starting with the [Book Search API](https://openlibrary.org/dev/docs/api/search), I wrote curl calls to the `/search.json` endpoint, changing values for `q`, `subject`, and `author` to see which gave me the most relevant results. 


```bash
curl https://openlibrary.org/search.json\?q=harry+potter
```
I found that q is the primary parameter for general searches, while subject and author can narrow down your focus. After that, I wrote small Python tests for each parameter to confirm they returned what I expected. This hands-on approach helped me figure out which parameters truly matter for relevance—namely q for a broad sweep, subject when I know the topic, and author when I want books by a specific person.

## Writing Test Coverage

I created a workflow `.github/workflows/test.yml` that checks out code, installs dependencies (e.g., pip install -r requirements.txt), and runs `pytest`. Whenever commits are push to the repository, GitHub Actions should automatically trigger on each push to run my tests.