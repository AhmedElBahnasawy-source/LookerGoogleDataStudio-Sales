# Sample Superstore

# Looker Studio - Calculated Fields 

Add a field:  Resource → Manage added data sources → EDIT → ADD A FIELD 

Baseline to protect:  9,994 rows   |   SUM(Sales) = 2,297,200.86 

# 1. Text Cleaning 

# Function | Field Name | Formula | Result

TRIM | Customer Clean TRIM(Customer Name) Removes extra spaces 

UPPER | Region Upper | UPPER(Region) | "WEST" 

LOWER | Segment Lower | LOWER(Segment) | "consumer" 

LENGTH | Name Length | LENGTH(Customer Name) | 11 

CONCAT | Full Location | CONCAT(City, ", ", State) | "Houston, Texas" 

SUBSTR | Product Short | SUBSTR(Product Name, 1, 20) | First 20 characters 

LEFT_TEXT | Order Prefix | LEFT_TEXT(Order ID, 2) | "CA" 

RIGHT_TEXT | Order Number | RIGHT_TEXT(Order ID, 6) | "152156" 

REPLACE | City Clean | REPLACE(City, " ", "-") | "New-York-City" 

CONTAINS_TEXT | Is Chair | CONTAINS_TEXT(Product Name, "Chair") | true / false 

# 2. Handling NULLs 

# Function | Field Name | Formula | Result 

IFNULL | Postal Safe | IFNULL(Postal Code, 0) | Replaces null with 0 

COALESCE | City Safe | COALESCE(City, "Unknown") | First non-null value 

NULLIF | Discount Nulled | NULLIF(Discount, 0) | Turns 0 into null 

IS NULL | Missing Flag | CASE WHEN Postal Code IS NULL THEN "Missing" ELSE "OK" END | Flags missing data

# 3. Conditional Logic 

# Function | Field Name | Formula | Result 

IF | Profit Status | IF(Profit > 0, "Profitable", "Loss") | Two outcomes 

CASE | Profit Tier | CASE WHEN Profit < 0 THEN "Loss" ... | Many outcomes - see below 

* CASE WHEN Profit < 0   THEN "1. Loss" 
    WHEN Profit < 50  THEN "2. Low" 
     WHEN Profit < 200 THEN "3. Medium" 
     ELSE                   "4. High" 
    END

# 4. Dates 

# Function | Field Name | Formula | Result 

YEAR | Order Year | YEAR(Order Date) | 2017 

MONTH | Order Month | MONTH(Order Date) | 3 

QUARTER | Order Quarter | QUARTER(Order Date) | 1 

WEEKDAY | Day of Week | WEEKDAY(Order Date) | Day number - check which day is 0 

FORMAT_DATETIME | Year-Month | FORMAT_DATETIME("%Y-%m", Order Date) | "2017-03" 

CURRENT_DATE | Days Since Order | DATE_DIFF(CURRENT_DATE(), Order Date) | Age of the order

# 5. Math 

# Function | Field Name | Formula | Result

ROUND Sales | Rounded | ROUND(Sales, 2) | 261.96  

ABS | Profit Abs | ABS(Profit) | Removes the minus sign 

CEIL | Sales Up | CEIL(Sales) | Rounds up  

FLOOR | Sales Down | FLOOR(Sales) | Rounds down

SQRT | Sales Sqrt | SQRT(Sales) | Square root 

POWER | Quantity Squared | POWER(Quantity, 2) | Quantity to the power 2 

# 6. Aggregation 

# Function | Field Name | Formula | Result

SUM | Total Sales | SUM(Sales) | 2,297,200.86

AVG | Average Sales | AVG(Sales) Average sales per row 

COUNT | Rows Count | COUNT(Order ID) | 9,994 

COUNT_DISTINCT | Orders Count | COUNT_DISTINCT(Order ID) | 5,009 

MAX / MIN | Max Profit | MAX(Profit) | 8,399.98 

STDDEV | Profit StdDev | STDDEV(Profit) | Spread of profit

Ratio | Profit Margin | SUM(Profit) / SUM(Sales) | Profit as % of sales 

Ratio | Avg Order Value | SUM(Sales) / COUNT_DISTINCT(Order ID) | Sales per order
