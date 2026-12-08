# Python-Data-Analysis-Project

# Christmas Sales Data Analysis

An exploratory data analysis of festive-season retail sales in Python, built to find out **who buys, where, and what** during the peak shopping period.

## Project Overview

This project cleans and analyses a dataset of 11,000+ customer orders, covering customer demographics, location, occupation, product category and amount spent (in GBP, £). The goal is to identify the customer segments that drive the most sales so a retailer could target them more effectively.

## Dataset

| Column             | Description                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------- |
| `User_ID`          | Customer ID                                                                                  |
| `Customer_Name`    | Customer first name                                                                          |
| `Product_ID`       | Unique product ID                                                                            |
| `Gender`           | Female / Male                                                                                |
| `Age Group`        | Age band (0-17, 18-25, 26-35, 36-45, 46-50, 51-55, 55+)                                      |
| `Age`              | Customer age                                                                                 |
| `Marital_Status`   | Coded 0 / 1 (assumed 0 = Unmarried, 1 = Married)                                             |
| `Region`           | UK region of the customer                                                                    |
| `Zone`             | Wider area (Southern England, Midlands, Northern England, Scotland, Wales, Northern Ireland) |
| `Occupation`       | Customer's sector                                                                            |
| `Product_Category` | Category of the product bought                                                               |
| `Orders`           | Number of orders placed                                                                      |
| `Amount_GBP`       | Amount spent in pounds (£)                                                                   |

## Tools Used

- Python 3
- pandas and NumPy for data handling
- Matplotlib and Seaborn for visualisation
- Jupyter Notebook

## Steps

1. **Data cleaning**
   - Checked every column for missing values (`isnull().sum()`); only `Amount_GBP` had gaps
   - Removed rows with missing amounts (12 rows, about 0.1%)
   - Verified and retained `Amount_GBP` as a `float64` data type to preserve exact decimal values (pence) and ensure accurate        total revenue calculations.
   - Noted that `Marital_Status` is stored as 0/1 with no labels, so 0 = Unmarried and 1 = Married is assumed
2. **Exploratory data analysis**
   - Gender, age group and marital status
   - Region and zone
   - Occupation
   - Product category
3. **Conclusions** drawn from the charts

## Key Findings

- Women account for about **70%** of total spending.
- The **26-35** age group spends the most of any age band.
- **London, the West Midlands and the South East** have the highest sales.
- **Food, Clothing & Apparel, Electronics & Gadgets and Footwear & Shoes** are the top product categories.
- Unmarried women aged 26-35 are the largest customer segment (about 17% of revenue, versus about 12% for married women of the same age), mainly buying Food, Footwear and Clothing & Apparel. (`Marital_Status`: 0 = Unmarried, 1 = Married, assumed.)
- **IT Sector, Healthcare, Aviation and Banking** are the top four occupations by revenue (13.9%, 12.3%, 11.9% and 10.1%).

## Conclusion

Women drive most sales, and the 26-35 age group spends the most. Unmarried women aged 26-35 from London, the West Midlands and the South East, working mainly in IT, Healthcare, Aviation and Banking, are a key segment, mainly buying Food, Footwear, Electronics & Gadgets and Clothing & Apparel.

## How to Run

```bash
git clone https://github.com/IndumathiDT/Python-Data-Analysis-Project.git
cd Python-Data-Analysis-Project
pip install jupyter pandas matplotlib seaborn
jupyter notebook
```

Then open the notebook and run the cells from top to bottom (**Kernel > Restart & Run All**).

## Possible Next Steps

- Add a time-based analysis if order dates become available
- Build a simple dashboard for the main charts
