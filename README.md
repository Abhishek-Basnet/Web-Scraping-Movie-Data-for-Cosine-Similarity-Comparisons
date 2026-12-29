# Web Scraping Movie Data for Cosine Similarity Comparisons

A Python script that scrapes movie, director, and cast information from [Metacritic](https://www.metacritic.com/), exports the dataset to CSV, and provides an interactive CLI to inspect movies, directors, and director-to-director cast overlap via cosine similarity.

## What It Does

1. **Scrapes Metacritic** (`pages 1-49`, release years `1910-2023`) using `requests` and `BeautifulSoup` to collect movie links, titles, directors, and cast lists.
2. **Exports CSV** — writes the collected data to `Abhishek_Basnet_movies.csv` with columns `Movie Title`, `Director(s)`, and `Cast`.
3. **Interactive analysis CLI** — prompts for one of three modes:
   - `movie` — look up a movie's director(s) and cast.
   - `director` — list a director's movies and frequent collaborators with counts.
   - `comparison` — compare two directors using the cosine similarity of their cast frequency vectors.

## Requirements

- Python 3
- `requests`
- `beautifulsoup4`

```bash
pip install requests beautifulsoup4
```

## Usage

```bash
python Web-Scraping-Movie-Data-for-Cosine-Similarity-Comparisons.py
```

When scraping completes, follow the prompt to choose `movie`, `director`, or `comparison`.

> **Note:** Because the script scrapes live HTML using specific Metacritic CSS class selectors, changes to Metacritic's page structure or anti-scraping protections may require updating the selectors in `Web-Scraping-Movie-Data-for-Cosine-Similarity-Comparisons.py`.