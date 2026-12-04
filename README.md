# Tesla and GameStop: Stock Price vs Revenue

A Python project that pulls historical stock prices and quarterly revenue for Tesla (TSLA) and GameStop (GME), then plots price against revenue to see how the two moved over time.

## What it does

- Downloads the full share price history for each company with `yfinance`
- Scrapes quarterly revenue tables from web pages using `requests`, `BeautifulSoup` and `pandas.read_html`
- Cleans the revenue data (removes `$` signs, commas and empty rows)
- Builds a two-panel Matplotlib dashboard for each company, with share price on top and revenue below

## Tools used

Python, pandas, yfinance, requests, BeautifulSoup, Matplotlib, Jupyter Notebook

## What the charts show

- **Tesla:** share price and revenue both rose strongly between 2018 and 2021.
- **GameStop:** the share price spiked sharply around 2021, while revenue showed no matching increase.

## Files

- `Revenue_Data_and_Building_a_Dashboard.ipynb`: the full notebook with code and outputs

## How to run it

1. Install the libraries: `pip install yfinance bs4 pandas matplotlib`
2. Open the notebook in Jupyter and run all cells in order.

## Note

This project was completed as part of the IBM "Python Project for Data Science" course on Coursera. The revenue data comes from the course's practice web pages, and the graphs stop at mid-2021.
