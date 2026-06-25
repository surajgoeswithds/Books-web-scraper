# Books Web Scraper

A Python web scraper that collects data on 1000 books from [books.toscrape.com](https://books.toscrape.com) using `requests` and `BeautifulSoup`.

## What it scrapes
- Book title
- Price (£)
- Star rating (One to Five)

## Files

| File | Description |
|------|-------------|
| `Requests module.ipynb` | Demo notebook — single page exploration (20 books) |
| `Requests module with BeautifulSoup.ipynb` | Complete scraper — all 50 pages (1000 books) |
| `Books_complete_data.csv` | Final output — 1000 books |

## Key concepts used
- `requests.get()` with `User-Agent` header to avoid bot detection
- `BeautifulSoup` with `html.parser` for HTML parsing
- CSS selectors via `.select()` and `.select_one()`
- UTF-8 encoding when saving HTML files
- Nested loops — outer over 50 pages, inner over 20 books per page
- `pandas` DataFrame for structuring and exporting data

## Important scraping lessons
- Always set `User-Agent` header — servers block requests without it
- Use `encoding='utf-8'` when writing HTML — avoids UnicodeEncodeError
- Always use f-strings in URLs inside loops
- Separate downloading (requests) from parsing (BeautifulSoup)

## How to run

```bash
pip install requests beautifulsoup4 pandas
```

Run `Requests module with BeautifulSoup.ipynb` top to bottom.

## Data sample

| Book Title | Price | Rating |
|------------|-------|--------|
| A Light in the Attic | 51.77 | Three |
| Sapiens | 54.23 | Five |
| Frankenstein | 38.00 | Two |