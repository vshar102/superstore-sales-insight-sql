# Super Store SQL Data Cleaning

## Overview
This repository contains a PostgreSQL data cleaning and analysis project based on a hypothetical Super Store database. The primary objective of this project is to apply advanced SQL techniques to clean dirty data, handle missing values, and extract meaningful business insights such as top-performing products by category.

## Project Tasks
The project is implemented in a Jupyter Notebook using SQL and tackles two main challenges:
1. **Identifying Top Products (`top_five_products_each_category`):**
   - Extracts the top 5 products within each category based on total sales.
   - Utilizes SQL window functions (`RANK() OVER(PARTITION BY ...)`), aggregations, `ROUND`, `CAST`, and `INNER JOIN`s between the `orders` and `products` tables.
2. **Imputing Missing Values (`impute_missing_values`):**
   - Detects missing/null values in the `quantity` column of the `orders` table.
   - Intelligently imputes these missing quantities by mathematically deducing the unit price of items from non-missing records (matching exact `product_id` and `discount` rates) and dividing the total sales by the calculated unit price.
   - Achieved using Common Table Expressions (CTEs) and self-joins.

## Database Schema (Data Dictionary)
The database consists of four main tables:

### `orders`
| Column | Definition | Data type |
|--------|------------|-----------|
| `row_id`| Unique Record ID | `INTEGER` |
| `order_id` | Identifier for each order in table | `TEXT` |
| `order_date` | Date when order was placed | `TEXT` |
| `market` | Market order_id belongs to | `TEXT` |
| `region` | Region Customer belongs to | `TEXT` |
| `product_id` | Identifier of Product bought | `TEXT` |
| `sales` | Total Sales Amount for the Line Item | `DOUBLE PRECISION` |
| `quantity` | Total Quantity for the Line Item | `DOUBLE PRECISION` |
| `discount` | Discount applied for the Line Item | `DOUBLE PRECISION` |
| `profit` | Total Profit earned on the Line Item | `DOUBLE PRECISION` |

### `returned_orders`
| Column | Definition | Data type |
|--------|------------|-----------|
| `returned`| Yes values for Order / Line Item Returned | `TEXT` |
| `order_id` | Identifier for each order in table | `TEXT` |
| `market` | Market order_id belongs to | `TEXT` |

### `people`
| Column | Definition | Data type |
|--------|------------|-----------|
| `person`| Name of Salesperson credited with Order | `TEXT` |
| `region` | Region Salesperson in operating in | `TEXT` |

### `products`
| Column | Definition | Data type |
|--------|------------|-----------|
| `product_id`| Unique Identifier for the Product | `TEXT` |
| `category` | Category Product belongs to | `TEXT` |
| `sub_category` | Sub Category Product belongs to | `TEXT` |
| `product_name` | Detailed Name of the Product | `TEXT` |

## Repository Structure
- `notebook.ipynb`: The main Jupyter Notebook containing the SQL data cleaning queries and outputs.
- `Project_Image.jpeg`: Graphic image for the project layout.
- `SuperStore_ERD.png`: The Entity-Relationship Diagram representing the relationships between the dataset tables.
