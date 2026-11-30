# Python-Data-Analysis-Project

# Christmas Sales Data Analysis

An exploratory data analysis of festive-season retail sales in Python, built to find out **who buys, where, and what** during the peak shopping period.

## Project Overview

This project cleans and analyses a dataset of 11,000+ customer orders, covering customer demographics, location, occupation, product category and amount spent (in GBP, £). The goal is to identify the customer segments that drive the most sales so a retailer could target them more effectively.

## Dataset

| Column | Description |
|---|---|
| `User_ID` | Unique customer ID |
| `Customer_Name` | Customer first name |
| `Product_ID` | Unique product ID |
| `Gender` | Female / Male |
| `Age_Group` | Age band (0-17, 18-25, 26-35, 36-45, 46-50, 51-55, 55+) |
| `Age` | Customer age |
| `Marital_Status` | Married / Unmarried |
| `Region` | UK region of the customer |
| `Zone` | Wider area (Southern England, Midlands, Northern England, Scotland, Wales, Northern Ireland) |
| `Occupation` | Customer's sector |
| `Product_Category` | Category of the product bought |
| `Orders` | Number of orders placed |
| `Amount_GBP` | Amount spent in pounds (£) |


## Tools Used

- Python 3
- pandas and NumPy for data handling
- Matplotlib and Seaborn for visualisation
- Jupyter Notebook

## Steps

1. **Data cleaning**
   - Dropped completely empty columns
   - Removed rows with missing amounts (12 rows, about 0.1%)
   - Checked for duplicates and stray whitespace in text columns
   - Converted codes to readable labels (e.g. `Marital_Status`, `Gender`) and fixed data types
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
- **Food, Clothing & Apparel, Electronics & Gadgets and Footwear** are the top product categories.
- Married women aged 26-35 working in IT, Banking and Aviation are a key customer segment, mainly buying Food, Footwear and Electronics.

## Conclusion

Women drive most sales, and the 26-35 age group spends the most. Married women aged 26-35 from London, the West Midlands and the South East, working in IT, Banking and Aviation, are a key segment, mainly buying Food, Footwear and Electronics.

## How to Run

```bash
git clone https://github.com/IndumathiDT/Python-Data-Analysis-Project.git
cd Python-Data-Analysis-Project/Christmas_Sales_Data
pip install jupyter pandas matplotlib seaborn
jupyter notebook
```

Then open the notebook and run the cells from top to bottom (**Kernel > Restart & Run All**).

## Possible Next Steps

- Add a time-based analysis if order dates become available
- Build a simple dashboard for the main charts
- Test whether the spending differences between segments are statistically significant
