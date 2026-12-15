# Python Book Web Scraper

A beginner-friendly web scraping project built with Python to extract book information from [Books to Scrape](https://books.toscrape.com/).

## Project Overview

The goal of this project was to practise web scraping by collecting book information from a website and storing the extracted data in a CSV file.

## Tasks completed

The following tasks were completed:

1. Sent HTTP Requests: Used the Requests library to access the website and retrieve its HTML content.
2. Parsed HTML:Used BeautifulSoup to analyse the website's HTML structure.
3. Extracted Book Details: Collected the following information:
   - Book titles
   - Prices
   - Star ratings
   - Availability
   - Book URLs
4. Implemented Pagination :Automatically navigated through multiple pages to collect information on all available books.
5. Stored the Data : Organised the extracted information using Python dictionaries and a list.
6. Data Processing : Converted the collected information into a Pandas DataFrame.
7. Exported the Results:Saved the scraped information into a CSV file named `books.csv`.

## Technologies Used

- Python
- Requests
- BeautifulSoup
- Pandas

## Installation

Install the required libraries:
pip install requests beautifulsoup4 pandas

## How to Run
web_scraping_project.py

After execution, the scraped data will be saved in `books.csv`.

## Skills Practised

- Web scraping
- HTTP requests
- HTML parsing
- Data extraction
- Pagination
- Python dictionaries and lists
- Data manipulation with Pandas
- CSV file handling

# Website

[Books to Scrape](https://books.toscrape.com/)

# Project Purpose

This project was created as a practical introduction to Python web scraping and data collection.
