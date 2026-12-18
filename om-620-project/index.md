# OM 620: Tools and Technologies for Business Analytics

This project was completed as part of my OM 620 coursework at California State University San Marcos. The main focus was **Safety Stock Calculation** using Python and data analytics to explore inventory management and demand variability.

The project used a transaction dataset containing 760,460 transactions. The goal was to clean and prepare the data, identify relevant products, analyze demand patterns, and calculate appropriate safety stock levels for different products. The analysis also compared two methods of calculating safety stock to better understand how different approaches can affect inventory requirements.

## Business Problem

Companies need to maintain enough inventory to meet customer demand while avoiding the costs of holding too much excess stock. However, customer demand can change from one order to another, and products take time to arrive after they are ordered. If demand is higher than expected during this time, a company risks running out of inventory.

Safety stock is additional inventory kept to help protect against unexpected changes in demand during replenishment lead times. The goal of this project was to use transaction data to calculate how much safety stock different products should have and examine how inventory requirements change depending on the desired service level.

## Project Analysis Steps

### Step 1: Understand the Dataset

The first step was to examine the original transaction dataset and understand the information available for the analysis. I used Python and pandas to review the dataset's structure, column names, data types, and summary statistics.

This helped identify the variables that would be important for the safety stock calculations, particularly SKU numbers, inventory types, stocking types, lead times, and order quantities.

### Step 2: Clean and Prepare the Data

Before performing the analysis, I reviewed the dataset for data quality issues that could affect the results. These included inconsistent column names, missing values, unusually large lead-time values, and negative unit prices and order quantities.

The cleaning process involved standardizing column names, investigating unusual numerical values, correcting lead-time values that appeared to contain extra zeros, and reviewing how missing information should be handled.

### Step 3: Identify Relevant Products and Explore Key Dimensions

After cleaning the data, I filtered the dataset to include finished goods (FG) that follow a make-to-stock (MTS) inventory strategy. This narrowed the analysis to the products relevant to the safety stock calculations.

I also explored additional information, including the number of unique SKUs, manufacturing sites, and divisions. Country codes were extracted from manufacturing site information, and I reviewed the highest and lowest order quantities. I also calculated total sales value using order quantity and unit price.

These steps helped provide a better understanding of the products and transactions included in the analysis.

### Step 4: Prepare the Data for Safety Stock Calculations

Before moving into the calculations, I revisited the original transaction dataset and made adjustments based on feedback from the initial analysis.

One important change was converting negative order quantities to positive values and filling missing values with "Unknown" rather than removing the affected transactions. I also repeated the necessary cleaning steps to make sure the data was prepared consistently for the safety stock calculations.

### Step 5: Summarize Demand and Lead Time by SKU

Once the data was prepared, I grouped the transactions by SKU to better understand demand patterns for each product. The analysis included 360 unique SKUs.

Using pandas, I calculated several descriptive statistics for order quantities, including the minimum, maximum, mean, median, variance, and standard deviation. Average lead time was also calculated for each SKU.

These statistics provided the information needed to estimate safety stock requirements and understand differences in demand between products.

### Step 6: Calculate Safety Stock at Different Service Levels

Using the demand and lead-time statistics, I calculated safety stock for each SKU at three different service levels:

- **75% service level:** A lower inventory buffer with a lower target for meeting demand from available stock.
- **90% service level:** A higher inventory buffer to provide additional protection against unexpected demand.
- **95% service level:** The highest inventory buffer of the three levels, providing the greatest target for meeting demand.

The calculations used the standard safety stock formula, along with the standard deviation of order quantities, average lead time, and z-scores associated with each service level. Comparing these levels helped demonstrate how higher service expectations can increase inventory requirements.

### Step 7: Evaluate Safety Stock Requirements Across SKUs

After calculating safety stock, I examined the results to better understand how inventory requirements varied across products. I focused on the 95% service level and identified the SKUs with the highest and lowest safety stock requirements.

Some of the main findings included:

- Safety stock ranged from approximately 35 to 347 units across the analyzed SKUs.
- The average safety stock was approximately 102 units, while the median was approximately 49 units.
- Safety stock requirements varied significantly between products.
- Higher levels of demand variability and longer replenishment lead times can result in greater inventory requirements.

Reviewing these results helped demonstrate why safety stock should be evaluated at the individual SKU level rather than using the same inventory buffer for every product.

### Step 8: Compare Normal and Non-Parametric Safety Stock Methods

The final step explored a non-parametric approach to safety stock calculation. The standard method assumes demand follows a normal distribution, while the non-parametric approach uses empirical quantiles from the actual order quantity data.

I compared the results from both methods at the 95% service level to examine differences in their averages, medians, and overall distributions.

This comparison provided another perspective on estimating inventory needs and helped demonstrate how the choice of calculation method can affect safety stock requirements across products.

## Tools and Skills Applied

Throughout this project, I gained experience applying several technical and analytical skills, including:

- **Python:** Writing code to clean, organize, and analyze data.
- **Pandas and NumPy:** Data manipulation, filtering, grouping, and calculations.
- **SciPy:** Statistical calculations, z-scores, and non-parametric analysis.
- **Jupyter Notebooks:** Organizing and documenting analytical work.
- **Data Cleaning:** Identifying unusual values, correcting errors, and handling missing information.
- **Supply Chain Analytics:** Exploring inventory management, demand variability, service levels, and safety stock.
- **Git and GitHub:** Managing and organizing project files and code.

## Project Repository

The original assignments and datasets, along with the combined Jupyter Notebook, are available in my [OM 620 GitHub repository](https://github.com/samantharoney/620).