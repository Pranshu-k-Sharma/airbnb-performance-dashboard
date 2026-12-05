# Airbnb Performance Dashboard

An interactive Power BI dashboard that analyses Airbnb listings, market share, pricing and guest ratings across 10 major cities.

## Preview
![Overview - New listings trend](screenshots/New%20listings%20graph.jpg)
![City Insights - Overall rating view](screenshots/Overall%20Rating.jpg)
![City Insights - Detailed rating view](screenshots/Detailed%20Rating.jpg)

## Project overview
This project explores how Airbnb grew from 2008 to 2021 and how 10 major cities compare on market share, pricing and guest satisfaction. The goal was to turn a large listings and reviews dataset into a clear, interactive report.

**Key numbers:** 279,712 listings · 10 cities · 182,024 hosts · 144 property types · 5,373,143 reviews

## Dashboard pages

### 1. Overview
- KPI cards for listings, cities, hosts, property types and reviews
- New listings trend by room type, annotated by lifecycle stage: introduction, growth, maturity, decline, reinvention and COVID-19

### 2. City Insights
- Market share by city with a cumulative % line (Pareto-style), split by Superhost and non-Superhost listings
- Average price by room type
- Ratings by city with a button toggle between a **detailed table** (value, cleanliness, communication, location, accuracy) and an **overall rating chart**

## Key insights
- Paris is the largest market at about 23% of listings, and the top 4 cities (Paris, New York, Sydney, Rome) hold about 58%.
- Over 90% of listings come from the first 8 cities; Hong Kong is the smallest market.
- New listings peaked at about 45K in 2015, fell, partly recovered by 2019, then dropped sharply with COVID-19.
- Entire Place is the dominant room type, followed by Private Room.
- Hotel rooms have the highest average price ($800) and private rooms the lowest ($462).
- Mexico City and Rio de Janeiro have the highest overall ratings; Hong Kong and Istanbul the lowest.

## Tools and techniques
- Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX measures (cumulative %, percentage of total)
- Bookmarks and buttons for the table/chart toggle
- Conditional formatting and annotated line charts

## Repository contents
| Item | Description |
|---|---|
| `airbnb.pdf` | Full export of the dashboard |
| `screenshots/` | Screenshots of each page and view |
| `Icons/` | Icons used for the toggle buttons |
| `air bnb logo.png` | Logo used in the report header |

## Download the Power BI file
The `.pbix` file is about 150 MB, which is over GitHub's 100 MB limit, so it's hosted on Google Drive. Drive can't preview .pbix files, so click **Download** and open it in Power BI Desktop (free).

[Download Airbnb.pbix](https://drive.google.com/file/d/1Ews1S6LUwDIYcvPhtTdSTYz-yb3bsYG_/view?usp=sharing)

## Data
Airbnb data for over 250K listings in 10 major cities, including information about hosts, pricing, location and room type, along with over 5 million historical reviews.

Source: Airbnb Listings & Reviews (https://mavenanalytics.io/data-playground/airbnb-listings-reviews).
The full dataset isn't included because of its size.

## Credits
Icons by [Icons8](https://icons8.com).

## Author
**Pranshu Sharma**
[LinkedIn](https://www.linkedin.com/in/pranshu-sharma-68554b263)
