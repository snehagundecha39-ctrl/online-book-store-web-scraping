# Online Book Store – Web Scraping and Data Analysis

## Project Overview
This project was completed as part of the CodeAlpha Data Analytics Internship. It uses Python web scraping techniques to collect book information from Books to Scrape, a website designed for practicing web scraping.

The collected data is cleaned, analysed, and visualized to identify patterns in book prices, ratings, and categories.

## Technologies Used
- Python
- Jupyter Notebook
- Requests
- BeautifulSoup
- Pandas
- Matplotlib
- Seaborn

## Dataset Information
The dataset was collected from https://books.toscrape.com/.

It contains information such as:
- Book Title
- Price
- Rating
- Availability
- Product URL
- Category

## Project Workflow
1. Connected to the Books to Scrape website using Requests.
2. Extracted book information using BeautifulSoup.
3. Scraped multiple catalogue pages.
4. Cleaned and converted price and rating columns.
5. Extracted book categories from product pages.
6. Performed exploratory data analysis.
7. Created visualizations to understand the collected data.
8. Exported the final dataset as a CSV file.

## Visualizations
- Distribution of Book Prices
- Distribution of Book Ratings
- Top 10 Categories by Number of Books
- Average Price by Category

## Files Included
- `Web_Scraping_Books.ipynb` – Complete source code and analysis.
- `scraped_books_dataset.csv` – Final scraped dataset.
- `README.md` – Project documentation.

## Conclusion
This project demonstrates how web scraping can be used to collect structured information from public webpages. The collected data was cleaned, analysed, and visualized to understand book pricing, ratings, and category distributions.

## Source
Books to Scrape: https://books.toscrape.com/

This is a practice website created for web scraping exercises.
