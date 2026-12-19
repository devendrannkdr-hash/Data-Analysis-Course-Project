# Data Analysis using NumPy and Pandas

> **Source and output note:** The questions and task requirements below follow the supplied assignment PDF. The code and sample outputs are taken from the attached Jupyter Notebook. No external sample data or sample results have been added.
>
> **Google folder link : [Google Colab](https://colab.research.google.com/drive/1P2QqCwQKLBM594-NiMfy3tRrpXn0tpIS?usp=drive_link)**

## Data Analysis using NumPy and Pandas

### Numpy Array Operations:
Problem Statement: To learn how to use NumPy for creating arrays, performing basic
array operations, and conducting numerical computations through analyzing
temperature data.

Scenario: You are given a list of daily average temperatures (in degrees Celsius)
recorded over two weeks. Your task is to use NumPy to analyze this data.

### Step wise Instructions:

1. Create a 1D NumPy Array:

Create a 1D NumPy array named temperatures_w1 for Week 1 with the
following values:
[22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9]

```python
import numpy as np

temperatures_w1 = np.array([22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9])

print(temperatures_w1)
```

**Sample output (from the attached notebook):**

```text
[22.5 25.3 20.8 23.4 26.1 24.8 21.9]
```

2. Inspection and Properties:

● Inspect the shape, data type, and the number of elements in the array.
Inspect the shape of the temperatures_w1 array.

```python
print("Shape:", temperatures_w1.shape)
print("Data Type:", temperatures_w1.dtype)
print("Number of Elements:", temperatures_w1.size)
```

**Sample output (from the attached notebook):**

```text
Shape: (7,)
Data Type: float64
Number of Elements: 7
```

3. Array Operations:

● Convert the temperatures_w1 from Celsius to Fahrenheit using the
formula: Fahrenheit = (Celsius * 9/5) + 32

● Find the maximum, minimum, and mean temperatures for the week.

```python
fahrenheit = (temperatures_w1 * 9/5) + 32

print("Fahrenheit:", fahrenheit)
print("Maximum:", np.max(temperatures_w1))
print("Minimum:", np.min(temperatures_w1))
print("Mean:", np.mean(temperatures_w1))
```

**Sample output (from the attached notebook):**

```text
Fahrenheit: [72.5  77.54 69.44 74.12 78.98 76.64 71.42]
Maximum: 26.1
Minimum: 20.8
Mean: 23.542857142857144
```

4. Array Slicing and Indexing:

● Extract the temperatures for the first three days of the week.

● Extract the temperatures for the weekend (last two days).

● Extract the temperatures for the middle three days of the week.

```python
# First three days
print(temperatures_w1[:3])

# Weekend (last two days)
print(temperatures_w1[-2:])

# Middle three days
print(temperatures_w1[2:5])
```

**Sample output (from the attached notebook):**

```text
[22.5 25.3 20.8]
[24.8 21.9]
[20.8 23.4 26.1]
```

5. Create a 2D Array:

Create a 2D NumPy array named temperatures where each row represents
temperatures for a different week:

★ Row 1: [22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9] (Week 1)

★ Row 2: [19.2, 22.5, 21.3, 24.0, 23.5, 22.8, 20.1] (Week 2)

```python
temperatures = np.array([
    [22.5, 25.3, 20.8, 23.4, 26.1, 24.8, 21.9],
    [19.2, 22.5, 21.3, 24.0, 23.5, 22.8, 20.1]
])

print(temperatures)
```

**Sample output (from the attached notebook):**

```text
[[22.5 25.3 20.8 23.4 26.1 24.8 21.9]
 [19.2 22.5 21.3 24.  23.5 22.8 20.1]]
```

6. Inspect and Slice the 2D Array:

● Inspect and print the shape, data type, and total number of elements in the
temperatures array.

● Extract the temperatures for each week and the weekends (last two days)
for both weeks.

```python
print("Shape:", temperatures.shape)
print("Data Type:", temperatures.dtype)
print("Total Elements:", temperatures.size)

# Week 1
print("Week 1:", temperatures[0])

# Week 2
print("Week 2:", temperatures[1])

# Weekends of both weeks
print("Weekends:", temperatures[:, -2:])
```

**Sample output (from the attached notebook):**

```text
Shape: (2, 7)
Data Type: float64
Total Elements: 14
Week 1: [22.5 25.3 20.8 23.4 26.1 24.8 21.9]
Week 2: [19.2 22.5 21.3 24.  23.5 22.8 20.1]
Weekends: [[24.8 21.9]
 [22.8 20.1]]
```

### Pandas Series:

1. Creating Pandas Series:

● Create a Pandas Series named marks with the following data:

-  Marks: 95, 92, 89, 85, 80

-  Custom Indices: 'Rank1', 'Rank2', 'Rank3', 'Rank4', 'Rank5'

```python
import pandas as pd

marks = pd.Series(
    [95, 92, 89, 85, 80],
    index=['Rank1', 'Rank2', 'Rank3', 'Rank4', 'Rank5']
)

print(marks)
```

**Sample output (from the attached notebook):**

```text
Rank1    95
Rank2    92
Rank3    89
Rank4    85
Rank5    80
dtype: int64
```

2. Indexing and Slicing:

● Use the integer index position to access the mark of the 1st rank student.

● Use the loc accessor to retrieve the marks of the top 3 ranks by
specifying their index labels.

● Use the iloc accessor to retrieve the mark of the 3rd rank student.

● Apply a boolean mask to filter the Series and retrieve the ranks where the
marks are greater than 90.

```python
# Integer position
print(marks.iloc[0])

# Top 3 ranks using loc
print(marks.loc[['Rank1', 'Rank2', 'Rank3']])

# Third rank using iloc
print(marks.iloc[2])

# Boolean filtering (marks greater than 90)
print(marks[marks > 90])
```

**Sample output (from the attached notebook):**

```text
95
Rank1    95
Rank2    92
Rank3    89
dtype: int64
89
Rank1    95
Rank2    92
dtype: int64
```

3. Manipulating Series:

● Modify the mark of the student with the 1st rank to 100.

● Remove the entry corresponding to the last rank from the Series.

● Compute the CGPA by dividing each mark in the Series by 10.

```python
# Modify first rank mark
marks.loc['Rank1'] = 100

# Remove last rank
marks = marks.drop('Rank5')

# Calculate CGPA
cgpa = marks / 10

print("Updated Marks:")
print(marks)

print("CGPA:")
print(cgpa)
```

**Sample output (from the attached notebook):**

```text
Updated Marks:
Rank1    100
Rank2     92
Rank3     89
Rank4     85
dtype: int64
CGPA:
Rank1    10.0
Rank2     9.2
Rank3     8.9
Rank4     8.5
dtype: float64
```

### Pandas DataFrame:

1. Creating Pandas DataFrame:

● Create a Pandas DataFrame named transactions with the following data:
-  TransactionID: 101, 102, 103, 104, 105, 106, 107, 108, 109, 110
-  ProductCategory: 'Electronics', 'Clothing', 'Electronics', 'Furniture',
'Clothing', 'Electronics', 'Furniture', 'Clothing', 'Furniture', 'Electronics'
-  Region: 'North', 'South', 'North', 'East', 'West', 'North', 'East', 'West',
'South', 'North'
-  Amount: 200, 150, 300, 450, 200, 250, 300, 180, 350, 400

```python
import pandas as pd

data = {
    'TransactionID': [101, 102, 103, 104, 105, 106, 107, 108, 109, 110],

    'ProductCategory': [
        'Electronics', 'Clothing', 'Electronics', 'Furniture',
        'Clothing', 'Electronics', 'Furniture', 'Clothing',
        'Furniture', 'Electronics'
    ],

    'Region': [
        'North', 'South', 'North', 'East', 'West',
        'North', 'East', 'West', 'South', 'North'
    ],

    'Amount': [200, 150, 300, 450, 200, 250, 300, 180, 350, 400]
}

transactions = pd.DataFrame(data)

print(transactions)
```

**Sample output (from the attached notebook):**

```text
   TransactionID ProductCategory Region  Amount
0            101     Electronics  North     200
1            102        Clothing  South     150
2            103     Electronics  North     300
3            104       Furniture   East     450
4            105        Clothing   West     200
5            106     Electronics  North     250
6            107       Furniture   East     300
7            108        Clothing   West     180
8            109       Furniture  South     350
9            110     Electronics  North     400
```

2. Data Exploration:

● Display the transactions DataFrame and its basic information, including
head, tail, shape, column names, and data types.

```python
# Display complete DataFrame
print("Complete DataFrame:")
print(transactions)

# Display first 5 rows
print("\nFirst 5 Rows:")
print(transactions.head())

# Display last 5 rows
print("\nLast 5 Rows:")
print(transactions.tail())

# Display shape
print("\nShape:")
print(transactions.shape)

# Display column names
print("\nColumn Names:")
print(transactions.columns)

# Display data types
print("\nData Types:")
print(transactions.dtypes)

# Display basic information
print("\nBasic Information:")
transactions.info()
```

**Sample output (from the attached notebook):**

```text
Complete DataFrame:
   TransactionID ProductCategory Region  Amount
0            101     Electronics  North     200
1            102        Clothing  South     150
2            103     Electronics  North     300
3            104       Furniture   East     450
4            105        Clothing   West     200
5            106     Electronics  North     250
6            107       Furniture   East     300
7            108        Clothing   West     180
8            109       Furniture  South     350
9            110     Electronics  North     400

First 5 Rows:
   TransactionID ProductCategory Region  Amount
0            101     Electronics  North     200
1            102        Clothing  South     150
2            103     Electronics  North     300
3            104       Furniture   East     450
4            105        Clothing   West     200

Last 5 Rows:
   TransactionID ProductCategory Region  Amount
5            106     Electronics  North     250
6            107       Furniture   East     300
7            108        Clothing   West     180
8            109       Furniture  South     350
9            110     Electronics  North     400

Shape:
(10, 4)

Column Names:
Index(['TransactionID', 'ProductCategory', 'Region', 'Amount'], dtype='object')

Data Types:
TransactionID       int64
ProductCategory    object
Region             object
Amount              int64
dtype: object

Basic Information:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 10 entries, 0 to 9
Data columns (total 4 columns):
 #   Column           Non-Null Count  Dtype 
---  ------           --------------  ----- 
 0   TransactionID    10 non-null     int64 
 1   ProductCategory  10 non-null     object
 2   Region           10 non-null     object
 3   Amount           10 non-null     int64 
dtypes: int64(2), object(2)
memory usage: 452.0+ bytes
```

● Display only the 'ProductCategory' and 'Amount' columns.

```python
result = transactions[['ProductCategory', 'Amount']]

print(result)
```

**Sample output (from the attached notebook):**

```text
  ProductCategory  Amount
0     Electronics     200
1        Clothing     150
2     Electronics     300
3       Furniture     450
4        Clothing     200
5     Electronics     250
6       Furniture     300
7        Clothing     180
8       Furniture     350
9     Electronics     400
```

● Retrieve the last 3 columns of the DataFrame using iloc or loc.

```python
result = transactions.iloc[:, -3:]

print(result)
```

**Sample output (from the attached notebook):**

```text
  ProductCategory Region  Amount
0     Electronics  North     200
1        Clothing  South     150
2     Electronics  North     300
3       Furniture   East     450
4        Clothing   West     200
5     Electronics  North     250
6       Furniture   East     300
7        Clothing   West     180
8       Furniture  South     350
9     Electronics  North     400
```

● Filter rows where the 'Region' is 'North' and 'Amount' is greater than 200.

```python
result = transactions[
    (transactions['Region'] == 'North') &
    (transactions['Amount'] > 200)
]

print(result)
```

**Sample output (from the attached notebook):**

```text
   TransactionID ProductCategory Region  Amount
2            103     Electronics  North     300
5            106     Electronics  North     250
9            110     Electronics  North     400
```

● Find the value counts for the 'ProductCategory' column.

```python
result = transactions['ProductCategory'].value_counts()

print(result)
```

**Sample output (from the attached notebook):**

```text
ProductCategory
Electronics    4
Clothing       3
Furniture      3
Name: count, dtype: int64
```

● Find the unique values in the 'Region' column.

```python
result = transactions['Region'].unique()

print(result)
```

**Sample output (from the attached notebook):**

```text
['North' 'South' 'East' 'West']
```

● Group by 'Region' and find the mean amount for each region.

```python
result = transactions.groupby('Region')['Amount'].mean()

print(result)
```

**Sample output (from the attached notebook):**

```text
Region
East     375.0
North    287.5
South    250.0
West     190.0
Name: Amount, dtype: float64
```

3. Manipulating the DataFrame:

● Modify the 'Amount' for the transaction with TransactionID 102 to 165.

```python
transactions.loc[
    transactions['TransactionID'] == 102, 'Amount'
] = 165

print(transactions)
```

**Sample output (from the attached notebook):**

```text
   TransactionID ProductCategory Region  Amount
0            101     Electronics  North     200
1            102        Clothing  South     165
2            103     Electronics  North     300
3            104       Furniture   East     450
4            105        Clothing   West     200
5            106     Electronics  North     250
6            107       Furniture   East     300
7            108        Clothing   West     180
8            109       Furniture  South     350
9            110     Electronics  North     400
```

● Add a new column 'Discount' by calculating 10% of the 'Amount'.

```python
transactions['Discount'] = transactions['Amount'] * 0.10

print(transactions)
```

**Sample output (from the attached notebook):**

```text
   TransactionID ProductCategory Region  Amount  Discount
0            101     Electronics  North     200      20.0
1            102        Clothing  South     165      16.5
2            103     Electronics  North     300      30.0
3            104       Furniture   East     450      45.0
4            105        Clothing   West     200      20.0
5            106     Electronics  North     250      25.0
6            107       Furniture   East     300      30.0
7            108        Clothing   West     180      18.0
8            109       Furniture  South     350      35.0
9            110     Electronics  North     400      40.0
```

● Remove the row with TransactionID 109.

```python
transactions = transactions[
    transactions['TransactionID'] != 109
]

print(transactions)
```

**Sample output (from the attached notebook):**

```text
   TransactionID ProductCategory Region  Amount  Discount
0            101     Electronics  North     200      20.0
1            102        Clothing  South     165      16.5
2            103     Electronics  North     300      30.0
3            104       Furniture   East     450      45.0
4            105        Clothing   West     200      20.0
5            106     Electronics  North     250      25.0
6            107       Furniture   East     300      30.0
7            108        Clothing   West     180      18.0
9            110     Electronics  North     400      40.0
```

● Delete the 'Discount' column from the DataFrame.

```python
transactions = transactions.drop(columns=['Discount'])

print(transactions)
```

**Sample output (from the attached notebook):**

```text
   TransactionID ProductCategory Region  Amount
0            101     Electronics  North     200
1            102        Clothing  South     165
2            103     Electronics  North     300
3            104       Furniture   East     450
4            105        Clothing   West     200
5            106     Electronics  North     250
6            107       Furniture   East     300
7            108        Clothing   West     180
9            110     Electronics  North     400
```
