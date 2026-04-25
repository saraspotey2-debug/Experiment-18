# Experiment-18
# Aim
Exploring Statistical and Specialized Data Visualization Techniques.
# Theory
1. Exploring statistical and specialized data visualization techniques in python involves using advanced charts like box plots, heatmaps, pair plots, violin plots, and KDE plots to analyze distributions, relationships, trends, and patterns in data.
2. import matplotlib.pyplot as plt – Imports Matplotlib plotting module as plt for creating graphs and charts.
3. import seaborn as sns – Imports Seaborn as sns for advanced statistical visualizations.
4. import pandas as pd – Imports Pandas as pd for data handling and DataFrame operations.
5. import numpy as np – Imports NumPy as np for numerical calculations and random data generation.
6. np.random.seed(0) – Sets the random seed to 0 for reproducible random numbers.
7. df = pd.DataFrame({...}) – Creates a DataFrame with Category, Values, Sales, and Profit columns.
8. Category': ['A', 'B', 'C', 'D', 'E'] – Adds category labels A to E.
9. 'Values': [0, 70, 30, 90, 60] – Adds numeric values for each category.
10. 'Sales': np.random.randint(100, 500, 5) – Generates 5 random Sales values between 100 and 500.
11. 'Profit': np.random.randint(10, 100, 5) – Generates 5 random Profit values between 10 and 100.
12. print(df.head()) – Displays the first 5 rows of the DataFrame.
13. plt.figure() – Creates a new figure for plotting the chart.
14. plt.fill_between(df['Category'], df['Values'], color='green', alpha=0.25) – Fills the area between the x-axis and Values with green color and 25% transparency.
15. plt.title("sara") – Adds the title "sara" to the chart.
16. plt.xlabel("Category") – Labels the x-axis as "Category".
17. plt.ylabel("Values") – Labels the y-axis as "Values".
18. plt.show() – Displays the chart on the screen.
19. sns.set_style("whitegrid") – Applies Seaborn's whitegrid style to give the chart a white background with grid lines.
20. plt.figure(figsize=(7,4)) – Creates a new figure with width 7 inches and height 4 inches.
21. plt.fill_between(df['Category'], df['Sales'], color='skyblue', alpha=0.5, label='Sales') – Fills the area under the Sales values with skyblue color, 50% transparency, and label "Sales".
22. plt.fill_between(df['Category'], df['Profit'], color='orange', alpha=0.5, label='Profit') – Fills the area under the Profit values with orange color, 50% transparency, and label "Profit".
23. 'Customer_ID': range(1, n+1) – Creates a Customer_ID column with sequential values from 1 to n.
24. df['Loan_Status'] = np.where(df['Credit_Score'] > 600, 'Approved', 'Rejected') – Creates a Loan_Status column that marks Approved if Credit_Score is greater than 600, otherwise Rejected.
25. plt.legend() – Displays a legend on the chart to identify different plotted data labels or categories.
26. plt.figure() – Creates a new figure for plotting the chart.
27. plt.pie(df['Values'], labels=df['Category'], autopct='%1.2f%%') – Creates a pie chart of Values with Category labels and percentage values shown up to 2 decimal places.
28.  plt.pie(df['Values'], labels=df['Category'], autopct='%1.1f%%') – Creates a pie chart of Values with Category labels and percentages shown to 1 decimal place.
29. entre_circle = plt.Circle((0,0), 0.70, fc='white') – Creates a white circle at the center with radius 0.70 to make a donut shape.
30. g = plt.gcf() – Gets the current figure object.
31. fig.gca().add_artist(centre_circle) – Adds the center circle to the current axes of the figure.
32. sns.boxplot(x=df['Values']) – Creates a Seaborn box plot of the Values column to show median, quartiles, spread, and outliers.
33. corr = df[['Sales', 'Profit']].corr() – Calculates the correlation matrix between the Sales and Profit columns.
34. sns.heatmap(corr, annot=True, cmap='coolwarm') – Creates a heatmap of the correlation matrix with values displayed and a coolwarm color map.
35. plt.scatter(df['Sales'], df['Profit'], s=df['Values']*10) – Creates a scatter plot of Sales vs Profit where marker size is based on Values multiplied by 10.
36. sns.scatterplot(x='Sales', y='Profit', size='Values', hue='Values', data=df, sizes=(50, 300), palette='viridis') – Creates a Seaborn bubble scatter plot of Sales vs Profit where bubble size and color represent Values using the viridis palette.
37. df.head() – Displays the first 5 rows of the DataFrame.
38. plt.boxplot(df['Loan_Amount']) – Creates a box plot of the Loan_Amount column to show its distribution, median, spread, and possible outliers.
39. plt.hist(df['Credit_Score'], bins=6, color='skyblue', edgecolor='black') – Creates a histogram of the Credit_Score column with 6 bins, skyblue bars, and black borders to show data distribution. 
# Conclusion 
Exploring statistical and specialized data visualization techniques in python helps analyze complex data using charts such as box plots, histograms, pie charts, area charts, heatmaps, and bubble plots. Libraries like Matplotlib and Seaborn make it easier to visualize distributions, trends, comparisons, correlations, and outliers effectively. These techniques improve data understanding, support better decision-making, and are widely used in data science, business analytics, and research.
