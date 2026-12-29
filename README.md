<p align="center">
  <a href="https://scrapfly.io/scrapers/goodreads"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Goodreads Scraper for Python. Books, lists and reviews." width="100%">
  </picture></a>
</p>

# Goodreads Scraper for Python

Pass a reading list URL to `scrape_list` or find books by title with `scrape_search`. Use `scrape_book` for details and `scrape_reviews` for reader feedback.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-goodreads) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/goodreads-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [goodreads.py](goodreads.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_book` | `url` | None |
| `scrape_list` | `url` | `enrich` |
| `scrape_reviews` | `url` | None |
| `scrape_search` | `query` | `max_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_list '{"url": "URL"}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_list`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "rank": {"type": ["integer", "null"]},
      "title": {"type": ["string", "null"]},
      "url": {"type": "string"},
      "author": {"type": ["string", "null"]},
      "author_url": {"type": ["string", "null"]},
      "image_url": {"type": ["string", "null"]},
      "avg_rating": {"type": ["number", "null"]},
      "ratings_count": {"type": ["integer", "null"]},
      "score": {"type": ["integer", "null"]},
      "votes": {"type": ["integer", "null"]}
    }
  }
}
```

<details>
<summary><code>scrape_book</code> · url, title, author, description</summary>

```json
{
  "type": "object",
  "properties": {
    "url": {"type": ["string", "null"]},
    "title": {"type": ["string", "null"]},
    "author": {
      "type": "object",
      "properties": {
        "name": {"type": ["string", "null"]},
        "url": {"type": ["string", "null"]}
      }
    },
    "description": {"type": ["string", "null"]},
    "image_url": {"type": ["string", "null"]},
    "genres": {"type": ["array", "null"], "items": {"type": "string"}},
    "num_pages": {"type": ["integer", "null"]},
    "format": {"type": ["string", "null"]},
    "language": {"type": ["string", "null"]},
    "isbn": {"type": ["string", "null"]},
    "awards": {"type": ["array", "null"], "items": {"type": "string"}},
    "first_published": {"type": ["string", "null"]},
    "rating": {
      "type": "object",
      "properties": {
        "average": {"type": ["number", "null"]},
        "ratings_count": {"type": ["integer", "null"]},
        "reviews_count": {"type": ["integer", "null"]}
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_reviews</code> · review_id, reviewer, reviewer_url, rating</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "review_id": {"type": "string"},
      "reviewer": {"type": ["string", "null"]},
      "reviewer_url": {"type": ["string", "null"]},
      "rating": {"type": ["integer", "null"]},
      "text": {"type": ["string", "null"]},
      "created_at": {"type": ["string", "null"]},
      "updated_at": {"type": ["string", "null"]},
      "likes": {"type": ["integer", "null"]},
      "comments": {"type": ["integer", "null"]},
      "spoiler": {"type": ["boolean", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · rank, title, url, author</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "rank": {"type": ["integer", "null"]},
      "title": {"type": "string"},
      "url": {"type": "string"},
      "author": {"type": ["string", "null"]},
      "author_url": {"type": ["string", "null"]},
      "image_url": {"type": ["string", "null"]},
      "avg_rating": {"type": ["number", "null"]},
      "ratings_count": {"type": ["integer", "null"]},
      "score": {"type": ["integer", "null"]},
      "votes": {"type": ["integer", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/goodreads-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
