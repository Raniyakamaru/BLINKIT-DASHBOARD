# SUPERMAKET SALES ANALYSIS DASHBOARD
Student Name: Raniya Kamaru | tools used: Microsoft Excel

## 1. Project Overview
The goal of the BlinkIT Grocery Sales Analysis project is to analyze grocery sales data in order to comprehend customer purchasing behaviors, outlet sales distribution, product performance, and the effect of product visibility on sales. Through data analysis, KPI calculations, pivot tables, and interactive dashboard visualizations, the project leverages Microsoft Excel to transform unfiltered grocery data into valuable business insights. Finding top-performing product categories, assessing outlet performance, comprehending sales contributions, and determining whether product visibility affects sales are the primary goals.

## 2. Data set
- Dataset Name: BlinkIT Grocery Data
- Source File: BLINKIT RANIYA.xlsx
- Business Domain: Grocery Retail / Supermarket Analytics
- Total Records: 8,523
- Core Dataset Columns: 12
- Product Categories: 16
- Outlet Types: 4
- Outlet Location Types: 3
- File Format: Excel (.xlsx)
  
## 3. Data preparation 
- Imported the BlinkIT grocery dataset into Microsoft Excel. Examined the dataset structure and column names. Identified numerical and categorical variables. Reviewed the dataset for inconsistencies.
- Checked for missing values. Checked for duplicate records. Identified missing values in Item Weight. Reviewed inconsistent labels in Item Fat Content, such as Low Fat and low fat. Verified numerical fields such as Sales and Item Visibility.
- Aggregated sales by product category.
- Identified the top four revenue-generating categories.
- Calculated sales contributions by outlet type.
- Compared sales across different product types and outlets.
- Analyzed the relationship between Item Visibility and Sales.
- Created KPI cards for key business metrics.
- Developed category-wise sales charts.
- Created outlet-wise sales comparisons.
- Built a product visibility versus sales scatter plot.
- Developed a stacked chart showing sales contribution from products.
- Designed a consolidated Excel dashboard.

## 4. KPI definitions
Total Sales                                   ₹1,201,681.49         Total revenue generated from all products                             SUM(Sales)
Average Sales Value                           ₹140.99.              Average sales value per dataset record                                AVERAGE(Sales)
Average Product Visibility                    0.066132041           Average visibility of products                                        AVERAGE(Item Visibility)
Top 4 Categories' Sales                       ₹608,093.41           Combined sales of the four highest-performing categories              SUM(Sales of Top 4 Categories)
Top 4 Categories' Sales Percentage            51%                   Percentage of total sales contributed by the top four categories      (Top 4 Categories' Sales / Total Sales) × 100
Remaining Categories' Sales                   ₹593,588.08           Combined sales of the remaining categories                            Total Sales − Top 4 Categories' Sales
Remaining Categories' Sales Percentage        49%                   Percentage of sales contributed by the remaining categories           CORREL(Item Visibility Range, Sales Range)

## 5. Dashboard Preview
<img width="752" height="332" alt="SUPERMARKET SALES DASHBOARD" src="https://github.com/user-attachments/assets/ba728afd-ca07-4bce-b987-4e4c1d6fbcd2" />

## 6. Key findings
- Total sales reached approximately ₹1.20 million. Average sales value per dataset record was ₹140.99. Average product visibility was approximately 0.0661. The business shows a significant contribution from a small group of leading product categories.
- Fruits and Vegetables generated the highest sales, approximately ₹178,124. Snack Foods ranked second with approximately ₹175,434. Household products ranked third with approximately ₹135,977. Frozen Foods ranked fourth with approximately ₹118,559. The top four categories generated ₹608,093.41, contributing approximately 50.6% of total sales.
- Supermarket Type 1 generated the highest sales of approximately ₹787,549.89. Grocery Stores generated approximately ₹151,939.15. Supermarket Type 2 generated approximately ₹131,477.78. Supermarket Type 3 generated approximately ₹130,714.67. Supermarket Type 1 contributed approximately 65.5% of overall sales.
- The correlation between product visibility and sales is approximately -0.001315. This indicates an almost negligible negative linear relationship. Product visibility alone does not appear to explain sales performance. Other factors, such as product category, pricing, outlet type, and customer preferences, may influence sales.
- Low Fat products contributed approximately ₹761,247.96 in sales. Regular Fat products contributed approximately ₹425,361.80. Low Fat products generated a higher share of total sales.

## 7. Recommendations
- Focus on High-Performing Product Categories. Maintain sufficient inventory for Fruits and Vegetables and Snack Foods. Prioritize the top four revenue-generating categories. Use targeted promotional strategies to maintain strong category performance.
- Improve Lower-Performing Categories. Investigate the reasons behind lower sales in categories such as Seafood and Breakfast. Review pricing and product availability. Introduce targeted marketing campaigns to improve demand.
- Focus on maintaining the strong performance of Supermarket Type 1. Identify successful operational practices that can be applied to other outlet types. Explore opportunities to improve sales in Grocery Stores and smaller supermarket formats.
- Do not rely on product visibility alone to increase sales. Analyze visibility alongside pricing, category, and outlet characteristics. Improve product placement based on actual customer purchasing patterns.
- Analyze the sales contribution of Low Fat and Regular products. Ensure product availability based on observed demand. Use category-level insights to support inventory planning.
- Monitor category-wise sales regularly. Track outlet performance to identify improvement opportunities. Use dashboard KPIs to support business planning and decision-making.

## 8. how to use the dashboard
- Download and open the BLINKIT RANIYA.xlsx workbook.
- Navigate to the dashboard worksheet or dashboard view.
- Review the KPI cards to understand overall sales performance.
- Explore the Total Sales Across Product Categories chart to identify top-performing products.
- Compare sales across different outlet types.
- Analyze the sales contribution from products using the stacked chart.
- Explore the Relationship Between Visibility and Sales scatter plot.
- Review the correlation insight to understand whether visibility has a meaningful linear relationship with sales.
- Compare different product categories and outlet formats to identify business opportunities.

## 9. Limitations
- The analysis is based on the available historical grocery sales dataset and does not represent real-time sales.
- Item Weight contains 1,463 missing values.
- Item Fat Content contains inconsistent labels that require standardization.
- Product visibility and sales correlation does not establish causation.
- The dashboard focuses primarily on sales performance rather than complete business profitability.









