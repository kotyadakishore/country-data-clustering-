📊 Country Clustering Analysis Using K-Means (Read Note)
1. Introduction
This project groups countries based on economic and health data using K-Means clustering. It helps classify countries into development levels.

2. Dataset
Total countries: 99
Variables:
Country – Name
Child Mortality – Death rate of children under 5
Exports – % of GDP
Health – Health spending
Imports – % of GDP
Income – Income per person
Inflation – Price increase rate
Life Expectancy – Average lifespan
Total Fertility – Children per woman
GDP per Capita – Income of country per person


3. Objectives
Group countries based on data
Identify developed & developing nations
Help in decision-making

4. Methodology
4.1 Libraries
Pandas, NumPy → Data
Matplotlib, Seaborn → Graphs
Scikit-learn → ML

4.2 Load Data
Use read_csv()
Check:
First rows
Shape (99 × 10)
Missing values (none)

4.3 Preprocessing
Remove country column
Keep only numbers

4.4 Scaling
Use StandardScaler
Makes all values equal scale

4.5 Elbow Method
Find best K (clusters)
Plot:
X → K value
Y → Inertia
Elbow point = best K

4.6 K-Means
Apply K-Means
Group countries into clusters

4.7 Visualization
Scatter plots
Examples:
Income vs Life Expectancy
GDP vs Child Mortality

5. Results
High-income countries:
High GDP
High life expectancy
Low-income countries:
High mortality
Low GDP

6. Conclusion

K-Means helps group countries and understand development levels.

7. Applications
Government planning
NGO support
Economic analysis
