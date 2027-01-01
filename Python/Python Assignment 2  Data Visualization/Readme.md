# Python Data Analysis – Assignment 2: Data Visualization

## **Python DA Assignment 2-Data Visualization**

### **Assignment Task Overview**

**Problem Statement**

Taxi services generate large amounts of trip data daily, which can be used to understand patterns and
improve operations. However, raw data often contains missing values and is difficult to interpret
without proper analysis.

In this project, you will act as a data analyst to clean, analyze, and visualize taxi data. You will handle
missing values, explore trends, and create visualizations to gain insights into fare, distance, and
customer behavior using Pandas, Matplotlib, and Seaborn

**Google folder link : [Google Colab](https://drive.google.com/drive/folders/1hXvTGaHSJNsdjnM7IPuOXWwy337J5Oaq?usp=drive_link)**

### **Assignment Tasks:**
1)Loading the Taxis Dataset using the following code:

```import seaborn as sns```

``` # Load the 'taxis' dataset```

``` df = sns.load_dataset("taxis")```


```python
# Import required libraries
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load the Taxis dataset
df = sns.load_dataset("taxis")

# Display first five records
df.head()
```


**Saved output:**


```text
pickup             dropoff  passengers  distance  fare   tip  \
0 2019-03-23 20:21:09 2019-03-23 20:27:24           1      1.60   7.0  2.15   
1 2019-03-04 16:11:55 2019-03-04 16:19:00           1      0.79   5.0  0.00   
2 2019-03-27 17:53:01 2019-03-27 18:00:25           1      1.37   7.5  2.36   
3 2019-03-10 01:23:59 2019-03-10 01:49:51           1      7.70  27.0  6.15   
4 2019-03-30 13:27:42 2019-03-30 13:37:14           3      2.16   9.0  1.10   

   tolls  total   color      payment            pickup_zone  \
0    0.0  12.95  yellow  credit card        Lenox Hill West   
1    0.0   9.30  yellow         cash  Upper West Side South   
2    0.0  14.16  yellow  credit card          Alphabet City   
3    0.0  36.95  yellow  credit card              Hudson Sq   
4    0.0  13.40  yellow  credit card           Midtown East   

            dropoff_zone pickup_borough dropoff_borough  
0    UN/Turtle Bay South      Manhattan       Manhattan  
1  Upper West Side South      Manhattan       Manhattan  
2           West Village      Manhattan       Manhattan  
3         Yorkville West      Manhattan       Manhattan  
4         Yorkville West      Manhattan       Manhattan
```

2)Handling Missing Values

● Check for missing values in the dataset and identify columns with missing data.


```python
# Create a copy of original dataset
df_clean = df.copy()

# Step 1: Check missing values
print("Missing Values Before Cleaning:")
print(df_clean.isnull().sum())

# Step 2: Define critical columns
critical_columns = [
    'pickup',
    'distance',
    'fare',
    'pickup_borough',
    'payment'
]

# Step 3: Remove rows with missing critical values
original_count = len(df_clean)

df_clean = df_clean.dropna(
    subset=critical_columns
).copy()

print("\nRows Removed:", original_count - len(df_clean))
print("Remaining Rows:", len(df_clean))

# Step 4: Identify numerical columns
numerical_columns = df_clean.select_dtypes(
    include='number'
).columns

# Step 5: Identify categorical columns
categorical_columns = df_clean.select_dtypes(
    include=['object', 'category', 'bool']
).columns

# Step 6: Numerical imputation using median
for column in numerical_columns:
    if df_clean[column].isnull().any():
        df_clean[column] = df_clean[column].fillna(
            df_clean[column].median()
        )

# Step 7: Categorical imputation using mode
for column in categorical_columns:
    if df_clean[column].isnull().any():
        mode_value = df_clean[column].mode()

        if not mode_value.empty:
            df_clean[column] = df_clean[column].fillna(
                mode_value.iloc[0]
            )

# Step 8: Convert pickup to datetime
df_clean['pickup'] = pd.to_datetime(df_clean['pickup'])

# Step 9: Verify cleaned data
print("\nMissing Values After Cleaning:")
print(df_clean.isnull().sum())

print("\nOriginal Dataset:", df.shape)
print("Cleaned Dataset:", df_clean.shape)

df_clean.head()
```


**Saved output:**


```text
Missing Values Before Cleaning:
pickup              0
dropoff             0
passengers          0
distance            0
fare                0
tip                 0
tolls               0
total               0
color               0
payment            44
pickup_zone        26
dropoff_zone       45
pickup_borough     26
dropoff_borough    45
dtype: int64

Rows Removed: 69
Remaining Rows: 6364

Missing Values After Cleaning:
pickup             0
dropoff            0
passengers         0
distance           0
fare               0
tip                0
tolls              0
total              0
color              0
payment            0
pickup_zone        0
dropoff_zone       0
pickup_borough     0
dropoff_borough    0
dtype: int64

Original Dataset: (6433, 14)
Cleaned Dataset: (6364, 14)
```


```text
pickup             dropoff  passengers  distance  fare   tip  \
0 2019-03-23 20:21:09 2019-03-23 20:27:24           1      1.60   7.0  2.15   
1 2019-03-04 16:11:55 2019-03-04 16:19:00           1      0.79   5.0  0.00   
2 2019-03-27 17:53:01 2019-03-27 18:00:25           1      1.37   7.5  2.36   
3 2019-03-10 01:23:59 2019-03-10 01:49:51           1      7.70  27.0  6.15   
4 2019-03-30 13:27:42 2019-03-30 13:37:14           3      2.16   9.0  1.10   

   tolls  total   color      payment            pickup_zone  \
0    0.0  12.95  yellow  credit card        Lenox Hill West   
1    0.0   9.30  yellow         cash  Upper West Side South   
2    0.0  14.16  yellow  credit card          Alphabet City   
3    0.0  36.95  yellow  credit card              Hudson Sq   
4    0.0  13.40  yellow  credit card           Midtown East   

            dropoff_zone pickup_borough dropoff_borough  
0    UN/Turtle Bay South      Manhattan       Manhattan  
1  Upper West Side South      Manhattan       Manhattan  
2           West Village      Manhattan       Manhattan  
3         Yorkville West      Manhattan       Manhattan  
4         Yorkville West      Manhattan       Manhattan
```

● Impute missing values using appropriate strategies based on the column type (e.g.,
using the mean, median, or mode for numerical columns and the mode for categorical
columns).

● For columns that are critical and cannot be reasonably imputed, remove rows with
missing values to maintain data integrity.

3)Visualizations using Matplotlib/Pandas Plot:


```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set_style("whitegrid")

# Convert pickup column to datetime format
df_clean['pickup'] = pd.to_datetime(df_clean['pickup'])
```

**★ Line Chart**

Plot a line chart to visualize the fare over time, using the pickup timestamp as the x-axis and
fare as the y-axis. Ensure the pickup column is converted to a datetime format before plotting.


```python
# Sort data by pickup timestamp
line_data = df_clean.sort_values('pickup')

# Create line chart
plt.figure(figsize=(12, 6))

plt.plot(
    line_data['pickup'],
    line_data['fare'],
    linewidth=1
)

# Add chart title and labels
plt.title('Taxi Fare Over Time')
plt.xlabel('Pickup Timestamp')
plt.ylabel('Fare ($)')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 11](outputs/cell_11_output_1.png)

**★ Bar Chart**

Create a bar chart to show the total fare for each pickup_borough. Group the data by
pickup_borough and sum the fare for each group.


```python
# Group data by pickup borough and calculate total fare
borough_fare = df_clean.groupby(
    'pickup_borough'
)['fare'].sum()

# Create bar chart
plt.figure(figsize=(10, 6))

borough_fare.plot(
    kind='bar',
    figsize=(10, 6)
)

# Add chart title and labels
plt.title('Total Taxi Fare by Pickup Borough')
plt.xlabel('Pickup Borough')
plt.ylabel('Total Fare ($)')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 13](outputs/cell_13_output_1.png)

**★ Pie Chart**

Plot a pie chart showing the distribution of trips based on the payment method (credit card,
cash, etc.). Each slice should represent the count of trips for a specific payment method.


```python
# Count trips by payment method
payment_counts = df_clean['payment'].value_counts()

# Create pie chart
plt.figure(figsize=(8, 8))

plt.pie(
    payment_counts,
    labels=payment_counts.index,
    autopct='%1.1f%%',
    startangle=90
)

# Add chart title
plt.title('Distribution of Trips by Payment Method')

plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 15](outputs/cell_15_output_1.png)

**★ Histogram**

Create a histogram to visualize the distribution of distance. Customize the number of bins for
better granularity and ensure the plot is easy to interpret.


```python
# Create histogram
plt.figure(figsize=(10, 6))

plt.hist(
    df_clean['distance'].dropna(),
    bins=20,
    edgecolor='black'
)

# Add chart title and labels
plt.title('Distribution of Taxi Trip Distance')
plt.xlabel('Distance (Miles)')
plt.ylabel('Number of Trips')

plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 17](outputs/cell_17_output_1.png)

**★ Box Plot**

Plot a box plot to visualize the distribution of tip amounts for each pickup_borough. Use
pickup_borough as the categorical axis and tip as the numeric axis.


```python
# Create box plot
plt.figure(figsize=(10, 6))

df_clean.boxplot(
    column='tip',
    by='pickup_borough',
    figsize=(10, 6)
)

# Add chart title and labels
plt.title('Distribution of Taxi Tips by Pickup Borough')
plt.suptitle('')
plt.xlabel('Pickup Borough')
plt.ylabel('Tip Amount ($)')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 19](outputs/cell_19_output_2.png)

4)Visualizations using Seaborn:


```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set_style("whitegrid")
```

**★ Count Plot**

Create a count plot to visualize the number of trips in each pickup_borough. The x-axis should
represent the boroughs, and the y-axis should show the count of trips.


```python
plt.figure(figsize=(10, 6))

sns.countplot(
    data=df_clean,
    x='pickup_borough'
)

plt.title('Number of Taxi Trips by Pickup Borough')
plt.xlabel('Pickup Borough')
plt.ylabel('Number of Trips')

plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 23](outputs/cell_23_output_1.png)

**★ Scatter Plot**

Plot a scatter plot to show the relationship between distance and fare. Use distance on the
x-axis and fare on the y-axis to visualize any correlation. Color the points based on the
pickup_borough to differentiate the trips by their respective boroughs.


```python
plt.figure(figsize=(10, 6))

sns.scatterplot(
    data=df_clean,
    x='distance',
    y='fare',
    hue='pickup_borough',
    alpha=0.6
)

plt.title('Relationship Between Taxi Distance and Fare')
plt.xlabel('Distance (Miles)')
plt.ylabel('Fare ($)')
plt.legend(title='Pickup Borough')

plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 25](outputs/cell_25_output_1.png)

**★ Heatmap**

Plot a heatmap to visualize the correlation between numerical variables such as distance, fare,
tip, tolls, and total. Use a correlation matrix to highlight the relationships.


```python
# Select numerical columns
numerical_data = df_clean[
    ['distance', 'fare', 'tip', 'tolls', 'total']
]

# Calculate correlation matrix
correlation_matrix = numerical_data.corr()

# Create heatmap
plt.figure(figsize=(10, 7))

sns.heatmap(
    correlation_matrix,
    annot=True,
    cmap='coolwarm',
    fmt='.2f',
    linewidths=0.5
)

plt.title('Correlation Heatmap of Taxi Numerical Variables')

plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 27](outputs/cell_27_output_1.png)

**★ Pair Plot**

Create a pair plot to visualize the pairwise relationships between distance, fare, tip, and total.
Color the data points according to the pickup_zone column. to compare how different zones
affect these variables.


```python
pair_data = df_clean[
    ['distance', 'fare', 'tip', 'total', 'pickup_zone']
].dropna()

# Select top 8 pickup zones
top_zones = pair_data['pickup_zone'].value_counts().head(8).index

pair_data = pair_data[
    pair_data['pickup_zone'].isin(top_zones)
]

# Random sampling
pair_sample = pair_data.sample(
    n=min(600, len(pair_data)),
    random_state=42
)

# Generate pair plot
sns.pairplot(
    data=pair_sample,
    vars=['distance', 'fare', 'tip', 'total'],
    hue='pickup_zone',
    diag_kind='hist',
    corner=True
)

plt.show()
```


**Saved output:**


![Output from notebook cell 29](outputs/cell_29_output_1.png)

**★ Violin Plot**

Plot a violin plot to show the distribution of fare for each payment method. Use the payment
method as the categorical axis and fare as the numeric axis to visualize its distribution.


```python
plt.figure(figsize=(10, 6))

sns.violinplot(
    data=df_clean,
    x='payment',
    y='fare',
    inner='quartile'
)

plt.title('Distribution of Taxi Fares by Payment Method')
plt.xlabel('Payment Method')
plt.ylabel('Fare ($)')

plt.tight_layout()
plt.show()
```


**Saved output:**


![Output from notebook cell 31](outputs/cell_31_output_1.png)

## 5) One-Page Summary – Findings and Conclusion

### Introduction
The objective of this assignment was to explore the Seaborn Taxis dataset using Python. Pandas was used for data loading and cleaning, while Matplotlib and Seaborn were used to create visualizations.

### Data Loading and Cleaning
The Taxis dataset was loaded into a Pandas DataFrame. Missing values were identified. Rows with missing values in critical columns required for the visualizations were removed. Remaining eligible numerical missing values were imputed using the median, and categorical missing values were imputed using the mode.

### Visualization Summary
- **Line Chart:** Examined taxi fare variation over pickup timestamps.
- **Bar Chart:** Compared total fare across pickup boroughs.
- **Pie Chart:** Showed the distribution of trips by payment method.
- **Histogram:** Examined the distribution of taxi trip distances.
- **Box Plot:** Compared tip distributions across pickup boroughs and highlighted potential outliers.
- **Count Plot:** Compared the number of trips across pickup boroughs.
- **Scatter Plot:** Examined the relationship between trip distance and fare, with pickup borough represented by colour.
- **Heatmap:** Displayed correlations among distance, fare, tip, tolls and total.
- **Pair Plot:** Compared pairwise relationships among distance, fare, tip and total for the eight most frequent pickup zones using a reproducible sample.
- **Violin Plot:** Compared fare distributions across payment methods.

### Conclusion
The assignment demonstrates how Python data-cleaning and visualization techniques can be used to explore taxi trip data. The charts provide different perspectives on trip frequency, fare, distance, tips, payment methods and relationships among numerical variables. Specific findings should be added after inspecting the generated charts.

### Tools and Technologies
Python, Google Colab, Pandas, Matplotlib and Seaborn.
