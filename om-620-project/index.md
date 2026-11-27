# OM 620: Tools and Technologies for Business Analytics

This project was completed as part of my OM 620 coursework at California State University San Marcos. The project focused on using Python and data analytics to explore inventory management and safety stock calculations. Across two assignments, I worked with a transaction dataset containing 760,460 transactions to clean and prepare the data, analyze product demand, and determine appropriate safety stock levels for different products.

## Business Problem

Companies need to maintain enough inventory to meet customer demand while avoiding the costs of holding too much excess stock. However, customer demand can change from one order to another, and products take time to arrive after they are ordered. If demand is higher than expected during this time, a company risks running out of inventory.

Safety stock is additional inventory kept to help protect against unexpected changes in demand during replenishment lead times. The goal of this project was to use transaction data to calculate how much safety stock different products should have and examine how inventory requirements change depending on the desired service level.

## Assignment 1: Data Cleaning

The first assignment focused on inspecting and cleaning the original transaction dataset before using it for further analysis. I used Python and pandas to identify data quality issues and make adjustments to prepare the data.

Some of the main tasks included:

- Inspecting the dataset's structure, column names, and summary statistics.
- Correcting inconsistent column names.
- Identifying unusually large lead times and correcting values that appeared to contain extra zeros.
- Identifying negative unit prices and converting them to positive values.
- Reviewing negative order quantities and missing values.
- Creating a country code column based on manufacturing site information.
- Filtering the data to focus on finished goods (FG) with a make-to-stock (MTS) inventory strategy.

This assignment helped me understand how important data quality is when using transaction data to make business and inventory decisions.

## Assignment 2: Safety Stock Calculation

The second assignment built on the data cleaning completed in Assignment 1 and incorporated feedback to improve the dataset. I corrected negative order quantities and handled missing values by filling them with "Unknown" rather than removing the affected rows.

After preparing the data, I focused on calculating safety stock for individual products, identified by their stock keeping unit (SKU). The analysis included 360 unique SKUs.

I used pandas to group and summarize transaction information for each SKU, including order quantity and lead time. I then used SciPy to calculate safety stock at three different service levels:

- **75% service level:** A lower inventory buffer with a lower target for meeting demand from available stock.
- **90% service level:** A higher inventory buffer to provide additional protection against unexpected demand.
- **95% service level:** The highest inventory buffer of the three levels, providing the greatest target for meeting demand.

The calculations used the standard deviation of order quantities, average lead time, and z-scores associated with each service level.

## Key Findings

The analysis showed that safety stock requirements vary significantly between products. Products with more variable demand and longer lead times generally require higher levels of safety stock.

Some of the main findings included:

- At the 95% service level, safety stock ranged from approximately 35 to 347 units across the analyzed SKUs.
- The average safety stock was approximately 102 units, while the median was approximately 49 units.
- Increasing the service level from 75% to 95% more than doubled safety stock for some products.
- Products with higher demand variability and longer lead times required more inventory protection.

I also completed a non-parametric analysis to compare safety stock calculations without relying on the assumption of a normal demand distribution. Comparing the two approaches helped demonstrate how different calculation methods can affect inventory recommendations.

## Tools and Skills Applied

Throughout this project, I gained experience applying several technical and analytical skills, including:

- **Python:** Writing code to clean, organize, and analyze data.
- **Pandas and NumPy:** Data manipulation, filtering, grouping, and calculations.
- **SciPy:** Statistical calculations, z-scores, and non-parametric analysis.
- **Jupyter Notebooks:** Organizing and documenting analytical work.
- **Data Cleaning:** Identifying outliers, correcting errors, and handling missing values.
- **Supply Chain Analytics:** Exploring inventory management, demand variability, service levels, and safety stock.
- **Git and GitHub:** Managing and organizing project files and code.

## Project Repository

The original assignments and datasets, along with the combined Jupyter Notebook, are available in my [OM 620 GitHub repository](https://github.com/samantharoney/620).