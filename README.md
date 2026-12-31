# Flipkart Pricing and Discount Analysis

Exploratory data analysis of 20,000 Flipkart products (2015-16 data).

## Key findings
- Clothing has the most products (6,198), followed by Jewellery (3,531).
- Among the top 10 categories, Automotive has the highest average discount (about 55%) and Beauty and Personal Care the lowest (about 20%).
- The average discount across all priced products is about 40.5%.
- Discounts cluster at 0-5% and around 50%.
- Allure Auto is the brand with the most products (469).

## Charts

### Top 10 categories by product count
![Top categories](charts/top_categories.png)

### Average discount in top 10 categories
![Average discount](charts/avg_discount.png)

### Discount distribution
![Discount distribution](charts/discount_distribution.png)

### Top 10 brands
![Top brands](charts/top_brands.png)

## Data cleaning
- Converted rating columns to numbers.
- Marked missing brands, fit types and colours in the brand column as "Unknown".
- Split the category text into main and sub category.
- Added a discount percentage column.

## Limitations
- About 91% of products have no rating, so ratings were not analysed.
- Prices are historical.
- The brand column may still contain wrong names.

## Dataset
## Dataset
Download `flipkart_com-ecommerce_sample.csv` from [Flipkart product sample from Kaggle](https://www.kaggle.com/datasets/PromptCloudHQ/flipkart-products) and place it inside a `data/` folder.

## How to run
1. Install libraries: `pip install -r requirements.txt`
2. Run the notebooks in `notebooks/` in order: 01, 02, 03.

## Folders
- `data/`: original and cleaned CSV files
- `notebooks/`: loading, cleaning and analysis
- `charts/`: saved charts