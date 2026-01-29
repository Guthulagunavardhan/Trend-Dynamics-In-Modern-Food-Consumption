# Trend-Dynamics-In-Modern-Food-Consumption

The large and complex Food.com recipe dataset cannot be efficiently analyzed using traditional data processing methods. This project addresses the need for a scalable Big Data approach using Hadoop and Apache Spark to extract meaningful recipe insights.

## Project Overview
This project analyzes large-scale recipe data from Food.com to identify trends in modern food consumption. The dataset includes thousands of recipes with ingredients, preparation steps, tags, and descriptions. Using Big Data frameworks, the project performs distributed data processing, feature extraction, and visualization to uncover patterns related to recipe complexity and ingredient usage.

The analysis is performed without using machine learning or natural language processing techniques, highlighting the effectiveness of Hadoop and Apache Spark for large structured datasets.

## Tech Stack
- **Programming Language:** Python  
- **Big Data Frameworks:** Apache Spark (PySpark), Hadoop  
- **Storage:** Hadoop Distributed File System (HDFS)  
- **Data Processing:** Spark DataFrames, Spark SQL  
- **Visualization:** Matplotlib, Seaborn, WordCloud  
- **Dataset Format:** CSV  

## Dataset
The Food.com recipe dataset contains the following fields:
- `id` – Unique recipe identifier  
- `name` – Recipe name  
- `description` – Recipe description  
- `ingredients` – List of ingredients  
- `steps` – Preparation steps  
- `tags` – Recipe categories (e.g., Vegetarian, Dessert)  
- `serves` – Number of servings  

The dataset is stored in HDFS to enable distributed and scalable processing.

## Implementation
1. **Data Ingestion:**  
   The dataset is uploaded to HDFS and loaded into PySpark using SparkSession.

2. **Data Preprocessing:**  
   - Removal of null values  
   - Text normalization  
   - Splitting ingredients and steps into lists  

3. **Feature Extraction:**  
   - Number of ingredients per recipe  
   - Number of preparation steps  
   - Description length  
   - Frequency of ingredients and tags  

4. **Analysis:**  
   - Aggregations and statistical analysis using Spark  
   - Correlation analysis between ingredients, steps, and description length  

5. **Visualization:**  
   - Boxplots and histograms for distribution analysis  
   - Scatter plots for relationship analysis  
   - Heatmaps for correlation  
   - Bar charts for top ingredients and tags  
   - Word clouds for visual trend representation  

## Results
- Most recipes contain a moderate number of ingredients and steps  
- Ingredients like salt, sugar, and butter are used frequently  
- Popular tags include Vegetarian, Dessert, and Quick  
- Recipes with more ingredients generally require more preparation steps  

## Conclusion
This project demonstrates the effective use of Hadoop and Apache Spark for analyzing large-scale recipe data. The combination of distributed processing and visualization techniques provides meaningful insights into food consumption trends and recipe patterns, showcasing the scalability and efficiency of Big Data analytics.
