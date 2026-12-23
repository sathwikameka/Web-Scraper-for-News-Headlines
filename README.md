# Web Scraper for News Headlines

## About the Project
This project is a simple Python web scraper that collects news headlines from a public news website. It uses Requests to fetch webpage content and BeautifulSoup to extract headline text from HTML elements.

## Features
- Fetches webpage HTML using Requests.
- Extracts news headlines using BeautifulSoup.
- Collects headlines from HTML heading tags.
- Saves extracted headlines into a `.txt` file.
- Automates basic data collection from a public website.

## Technologies Used
- Python 3
- Requests
- BeautifulSoup
- VS Code

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install requests beautifulsoup4
```

3. Open the project folder in VS Code.
4. Run the Python script:

```bash
python news_scraper.py
```

5. Open `headlines.txt` to view the collected headlines.

## Project Files
- `news_scraper.py` – Python script for scraping news headlines.
- `headlines.txt` – Text file containing the extracted headlines.

## Learning Outcomes
- Understanding web scraping.
- Working with HTTP requests.
- Understanding HTML structure and tags.
- Parsing webpage content using BeautifulSoup.
- Saving extracted data into text files.

## Project Type
Beginner Python Project
