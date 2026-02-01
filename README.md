# 🎬 IMDb Top 250 Movies Scraper

A Python-based web scraping project that extracts the **IMDb Top 250 Movies** including **title, release year, and IMDb rating**, and stores the data into a CSV file for analysis.

This project demonstrates real-world **web scraping, data extraction, and data storage** using Python.

---

## 🚀 Features

* Scrapes live data from IMDb
* Extracts:

  * Movie Title
  * Release Year
  * IMDb Rating
* Stores data in a structured CSV file
* Clean and beginner-friendly implementation
* Uses industry-standard libraries

---

## 🛠️ Tech Stack

| Tool            | Purpose                      |
| --------------- | ---------------------------- |
| `requests`      | Fetch HTML from IMDb         |
| `BeautifulSoup` | Parse and extract movie data |
| `pandas`        | Store and export data to CSV |
| `Python`        | Core programming language    |

---

## 📂 Project Structure

```
IMDb-Top-250-Scraper/
│
├── imdb_scraper.py   (or notebook file)
├── imdb_top_250_movies.csv
└── README.md
```

---

## 📦 Installation

Install required libraries:

```bash
pip install requests beautifulsoup4 pandas
```

---

## ▶️ How to Run

1. Clone this repository or download the files
2. Run the Python file or Jupyter Notebook

```bash
python imdb_scraper.py
```

or open the notebook and run all cells.

After execution, a file named:

```
imdb_top_250_movies.csv
```

will be generated containing the scraped data.

---

## 📊 Sample Output

| Title                    | Year | Rating |
| ------------------------ | ---- | ------ |
| The Shawshank Redemption | 1994 | 9.3    |
| The Godfather            | 1972 | 9.2    |
| The Dark Knight          | 2008 | 9.1    |

---

## 🧠 What You Learn From This Project

* How real websites structure data
* How to use **CSS selectors** in BeautifulSoup
* How to handle HTTP requests properly
* How to convert raw data into CSV format
* How data scraping works in production

---

## ⚠️ Disclaimer

This project is for **educational purposes only**.
IMDb data belongs to IMDb. Always follow a website’s **robots.txt** and **terms of service**.

---

## 🌟 Future Improvements

* Add movie rank
* Add movie URLs
* Scrape genres and duration
* Store data in a database
* Build a web dashboard with this data

---
