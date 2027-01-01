## **Module End  Assignment: Python For Data Analysis**
## **Social Media Engagement Analytics**

### **Assignment Task Overview**
### **Project Title: Social Media Engagement Analytics Using Python**

### **Problem Statement**

Social media platforms generate massive volumes of engagement data—likes, comments, shares, impressions, watch time, and more. Analyzing such data helps companies understand user behavior, identify trends, and improve content performance.
In this assignment, you will work with a social media dataset containing social media engagement metrics. The task involves data cleaning, transformation, NumPy/Pandas operations, exploratory data analysis, visualizations, and generating insights.

**Google folder link : [Google Colab](https://drive.google.com/drive/folders/1hXvTGaHSJNsdjnM7IPuOXWwy337J5Oaq?usp=sharing)**

**Dataset Provided : [social_media_engagement_5000.csv](https://github.com/GeethaGunasekaran1/Dataset_rep/blob/main/social_media_engagement_5000.csv)**

**Assignment Tasks**

**Task 1 — Data Import & Setup**

Import CSV using Pandas

**Notebook output:**

```text
Dataset imported successfully!
Number of Rows: 5000
Number of Columns: 19

user_id   age  gender country  post_id post_type post_category    likes  \
0    25795  43.0  Female  Brazil   496713     image       fitness   7011.0   
1    10860  33.0    Male  Brazil   157326      reel          food  11750.0   
2    86820  32.0  Female      UK   109864      text          food   4862.0   
3    64886  51.0   Other  France   848877      text       fitness   5350.0   
4    16265  34.0   Other      UK   449706     image       fitness  12682.0   

   comments  shares  watch_time_sec  impression_count   posted_at  \
0     354.0  1157.0            5726             44650  17-12-2022   
1    2606.0  1807.0            5947             80216  02-06-2023   
2     344.0   955.0            6946             44858  07-05-2023   
3    1083.0  1049.0             229             70455  12-02-2023   
4    2735.0  1300.0            4798              6019  23-05-2023   

   follower_count  is_verified device_type sentiment               hashtags  \
0           81734        False      mobile  negative  #foodie #travel #love   
1            5963        False      mobile  negative               #fitness   
2          501783        False      tablet  positive                #foodie   
3          480212        False      mobile  negative    #music #foodie #fun   
4          383936        False      mobile  negative                #travel   

   engagement_rate  
0         0.190862  
1         0.201493  
2         0.137345  
3         0.106195  
4         2.777372
```

Check/convert data types

**Notebook output:**

```text
DATA TYPES OF DATASET COLUMNS

Data Type
user_id              int64
age                float64
gender              object
country             object
post_id              int64
post_type           object
post_category       object
likes              float64
comments           float64
shares             float64
watch_time_sec       int64
impression_count     int64
posted_at           object
follower_count       int64
is_verified           bool
device_type         object
sentiment           object
hashtags            object
engagement_rate    float64

DATASET INFORMATION
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5000 entries, 0 to 4999
Data columns (total 19 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   user_id           5000 non-null   int64  
 1   age               4850 non-null   float64
 2   gender            4850 non-null   object 
 3   country           5000 non-null   object 
 4   post_id           5000 non-null   int64  
 5   post_type         5000 non-null   object 
 6   post_category     5000 non-null   object 
 7   likes             4850 non-null   float64
 8   comments          4850 non-null   float64
 9   shares            4850 non-null   float64
 10  watch_time_sec    5000 non-null   int64  
 11  impression_count  5000 non-null   int64  
 12  posted_at         5000 non-null   object 
 13  follower_count    5000 non-null   int64  
 14  is_verified       5000 non-null   bool   
 15  device_type       5000 non-null   object 
 16  sentiment         4850 non-null   object 
 17  hashtags          5000 non-null   object 
 18  engagement_rate   5000 non-null   float64
dtypes: bool(1), float64(5), int64(5), object(8)
memory usage: 708.1+ KB
```

Convert date columns to datetime

**Notebook output:**

```text
UPDATED DATE COLUMN INFORMATION
Column Name : posted_at
Data Type   : datetime64[ns]

SAMPLE CONVERTED DATE VALUES

posted_at
0 2022-12-17
1 2023-06-02
2 2023-05-07
3 2023-02-12
4 2023-05-23
```

**Task 2 — Data Cleaning**

**Cleaning Missing Data**

Detect missing values (isnull(), isna())

**Notebook output:**

```text
MISSING VALUES USING isnull()

Missing Values
user_id                        0
age                          150
gender                       150
country                        0
post_id                        0
post_type                      0
post_category                  0
likes                        150
comments                     150
shares                       150
watch_time_sec                 0
impression_count               0
posted_at                      0
follower_count                 0
is_verified                    0
device_type                    0
sentiment                    150
hashtags                       0
engagement_rate                0

MISSING VALUES USING isna()

TOTAL MISSING VALUES: 900
```

Handle using: dropna(), fillna(), median/mode, forward/backward-fill

**Notebook output:**

```text
1. Original Dataset Shape: (5000, 19)
2. Shape After dropna(): (4850, 19)

3. Median Values:

Median
age          38.0
likes     10105.5
comments   1497.0
shares     1012.0

4. Mode Values:
gender: Male
sentiment: positive

5. Missing Values After Median and Mode Imputation:

Remaining Missing Values
user_id                                  0
age                                      0
gender                                   0
country                                  0
post_id                                  0
post_type                                0
post_category                            0
likes                                    0
comments                                 0
shares                                   0
watch_time_sec                           0
impression_count                         0
posted_at                                0
follower_count                           0
is_verified                              0
device_type                              0
sentiment                                0
hashtags                                 0
engagement_rate                          0

6. Missing Values After Forward Fill:

7. Missing Values After Backward Fill:

8. Total Remaining Missing Values in Main Dataset: 0
```

**Duplicate Handling- Identify & remove duplicates**

**Notebook output:**

```text
Total Number of Duplicate Records: 0
No duplicate records found.
Original Number of Records: 5000
Records After Removing Duplicates: 5000
Total Duplicate Records Removed: 0
Final Dataset Shape: (5000, 19)
```

**Data Formatting**

Fix incorrect data types

**Notebook output:**

```text
Updated Data Types:

Data Type
user_id                    int64
age                        int64
gender                    object
country                   object
post_id                    int64
post_type                 object
post_category             object
likes                    float64
comments                 float64
shares                   float64
watch_time_sec             int64
impression_count           int64
posted_at         datetime64[ns]
follower_count             int64
is_verified                 bool
device_type               object
sentiment                 object
hashtags                  object
engagement_rate          float64

Updated Dataset Information:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5000 entries, 0 to 4999
Data columns (total 19 columns):
 #   Column            Non-Null Count  Dtype         
---  ------            --------------  -----         
 0   user_id           5000 non-null   int64         
 1   age               5000 non-null   int64         
 2   gender            5000 non-null   object        
 3   country           5000 non-null   object        
 4   post_id           5000 non-null   int64         
 5   post_type         5000 non-null   object        
 6   post_category     5000 non-null   object        
 7   likes             5000 non-null   float64       
 8   comments          5000 non-null   float64       
 9   shares            5000 non-null   float64       
 10  watch_time_sec    5000 non-null   int64         
 11  impression_count  5000 non-null   int64         
 12  posted_at         5000 non-null   datetime64[ns]
 13  follower_count    5000 non-null   int64         
 14  is_verified       5000 non-null   bool          
 15  device_type       5000 non-null   object        
 16  sentiment         5000 non-null   object        
 17  hashtags          5000 non-null   object        
 18  engagement_rate   5000 non-null   float64       
dtypes: bool(1), datetime64[ns](1), float64(4), int64(6), object(7)
memory usage: 708.1+ KB

Total Missing Values: 0
```

Standardize categories (e.g., gender labels)

**Notebook output:**

```text
=====================================================================================
                 CATEGORICAL DATA STANDARDIZATION REPORT
=====================================================================================

<pandas.io.formats.style.Styler at 0x7c65f594b610>

=====================================================================================
STANDARDIZATION VALIDATION
=====================================================================================
Total Categorical Columns Processed : 6
Total Dataset Records              : 5000
Total Missing Values               : 0
Standardization Status             : Successfully Completed
=====================================================================================
```

Correct unrealistic values in likes, comments, shares

**Notebook output:**

```text
==========================================================================================
             ENGAGEMENT METRICS - DATA QUALITY VALIDATION REPORT
==========================================================================================

<pandas.io.formats.style.Styler at 0x7c65f4570550>

==========================================================================================
VALIDATION SUMMARY
==========================================================================================
Total Records Checked : 5000
Columns Checked       : 3
Total Negative Values : 0
Total Missing Values  : 0
==========================================================================================
```

**Feature Cleaning**

Extract hashtag count

**Notebook output:**

```text
=====================================================================================
                  HASHTAG COUNT EXTRACTION REPORT
=====================================================================================

<pandas.io.formats.style.Styler at 0x7c65f594b610>

=====================================================================================
                     HASHTAG COUNT SUMMARY
=====================================================================================

<pandas.io.formats.style.Styler at 0x7c65f97de850>

New Column Data Type: int64
Hashtag Count Extraction: Successfully Completed
```

Clean sentiment labels

**Notebook output:**

```text
=====================================================================================
                 SENTIMENT LABEL CLEANING REPORT
=====================================================================================

1. SENTIMENT LABELS BEFORE CLEANING

Sentiment  Record Count
0  positive          2513
1   neutral          1527
2  negative           960

2. SENTIMENT LABELS AFTER CLEANING

<pandas.io.formats.style.Styler at 0x7c65f594b610>

=====================================================================================
                    SENTIMENT CLEANING VALIDATION
=====================================================================================
Total Records              : 5000
Unique Sentiment Labels    : 3
Sentiment Categories       : ['negative', 'positive', 'neutral']
Missing Sentiment Values   : 0
Cleaning Status            : Successfully Completed
=====================================================================================
```

**Task 3 — Data Exploration using Pandas**

**Perform the following:**

View dataset structure using head(), tail(), shape, and columns.

**Notebook output:**

```text
====================================================================================================
                       SOCIAL MEDIA ENGAGEMENT DATASET - STRUCTURE OVERVIEW
====================================================================================================

1. FIRST 5 RECORDS - head()

<pandas.io.formats.style.Styler at 0x7c65f4570550>

2. LAST 5 RECORDS - tail()

3. DATASET DIMENSIONS - shape

<pandas.io.formats.style.Styler at 0x7c65f97de710>

4. DATASET COLUMN NAMES - columns

====================================================================================================
                           DATASET STRUCTURE SUMMARY
====================================================================================================
Total Records       : 5,000
Total Columns       : 20
Total Data Cells    : 100,000
Dataset Status      : Successfully Loaded and Structured
====================================================================================================
```

Check data types and info with info() and dtypes.

**Notebook output:**

```text
====================================================================================================
                  SOCIAL MEDIA ENGAGEMENT - DATA TYPE & INFORMATION REPORT
====================================================================================================

1. COLUMN DATA TYPES - dtypes

<pandas.io.formats.style.Styler at 0x7c65f4570550>

2. DATASET INFORMATION - info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 5000 entries, 0 to 4999
Data columns (total 20 columns):
 #   Column            Non-Null Count  Dtype         
---  ------            --------------  -----         
 0   user_id           5000 non-null   int64         
 1   age               5000 non-null   int64         
 2   gender            5000 non-null   string        
 3   country           5000 non-null   string        
 4   post_id           5000 non-null   int64         
 5   post_type         5000 non-null   string        
 6   post_category     5000 non-null   string        
 7   likes             5000 non-null   float64       
 8   comments          5000 non-null   float64       
 9   shares            5000 non-null   float64       
 10  watch_time_sec    5000 non-null   int64         
 11  impression_count  5000 non-null   int64         
 12  posted_at         5000 non-null   datetime64[ns]
 13  follower_count    5000 non-null   int64         
 14  is_verified       5000 non-null   bool          
 15  device_type       5000 non-null   string        
 16  sentiment         5000 non-null   string        
 17  hashtags          5000 non-null   object        
 18  engagement_rate   5000 non-null   float64       
 19  hashtag_count     5000 non-null   int64         
dtypes: bool(1), datetime64[ns](1), float64(4), int64(7), object(1), string(6)
memory usage: 747.2+ KB

3. DATA TYPE DISTRIBUTION

Data Type  Number of Columns
0           int64                  7
1          string                  6
2         float64                  4
3  datetime64[ns]                  1
4            bool                  1
5          object                  1

====================================================================================================
                       DATASET VALIDATION SUMMARY
====================================================================================================
Total Records          : 5000
Total Columns          : 20
Total Missing Values   : 0
Total Memory Usage     : 2388.89 KB
Data Type Check        : Completed
====================================================================================================
```

Generate summary statistics using describe().

**Notebook output:**

```text
====================================================================================================
             SOCIAL MEDIA ENGAGEMENT - SUMMARY STATISTICS REPORT
====================================================================================================

1. NUMERICAL SUMMARY STATISTICS

<pandas.io.formats.style.Styler at 0x7c65f97de990>

2. CATEGORICAL SUMMARY STATISTICS

3. SUMMARY VALIDATION

<pandas.io.formats.style.Styler at 0x7c65f97de850>

Summary Statistics Generated Successfully!
====================================================================================================
```

Analyze categorical distributions using value_counts(), unique(), and nunique().

**Notebook output:**

```text
====================================================================================================
             SOCIAL MEDIA ENGAGEMENT - CATEGORICAL DISTRIBUTION REPORT
====================================================================================================

1. NUMBER OF UNIQUE CATEGORIES - nunique()

<pandas.io.formats.style.Styler at 0x7c65f97de990>

2. DISTINCT CATEGORY VALUES - unique()

GENDER (3 Unique Categories)
female, male, other

COUNTRY (10 Unique Categories)
brazil, uk, france, canada, japan, australia, india, uae, germany, usa

POST_TYPE (4 Unique Categories)
image, reel, text, video

POST_CATEGORY (8 Unique Categories)
fitness, food, tech, travel, fashion, lifestyle, education, music

DEVICE_TYPE (3 Unique Categories)
mobile, tablet, desktop

SENTIMENT (3 Unique Categories)
negative, positive, neutral

HASHTAGS (761 Unique Categories)
#foodie #travel #love, #fitness, #foodie, #music #foodie #fun, #travel, #music, #travel #music #fitness, #music #fun #fitness, #lifestyle #love, #tech, #fun #fashion #love, #foodie #lifestyle, #foodie #fashion, #reels, #foodie #fun #lifestyle, #love #fashion #fitness, #foodie #travel #fitness, #foodie #fitness, #fun, #reels #fashion, #fashion, #fitness #love, #foodie #tech #fitness, #love #music, #love #foodie, #lifestyle, #fashion #fitness #reels, #reels #tech, #tech #fitness, #music #lifestyle #love, #lifestyle #fun #music, #fitness #tech, #reels #foodie #travel, #tech #fun #foodie, #fun #reels, #love #music #travel, #foodie #music #love, #fashion #foodie #love, #tech #reels, #love, #tech #music #foodie, #love #music #fitness, #travel #fashion #reels, #love #fitness, #foodie #lifestyle #reels, #reels #music #tech, #music #fun, #fitness #love #fun, #fashion #reels #music, #travel #music, #reels #fitness #tech, #lifestyle #reels #fitness, #fun #fitness, #fun #fashion #lifestyle, #reels #travel, #foodie #travel #fun, #fashion #foodie #fitness, #reels #tech #fun, #fitness #foodie, #music #foodie, #reels #lifestyle, #travel #fun, #reels #love, #music #reels, #fitness #travel, #music #travel #fashion, #lifestyle #travel #foodie, #lifestyle #music, #fashion #fitness #love, #tech #love, #fashion #foodie, #lifestyle #foodie #music, #fitness #music #love, #love #tech, #music #love, #music #travel #love, #foodie #tech #love, #music #tech #love, #lifestyle #fitness, #reels #love #travel, #travel #lifestyle, #fun #music #travel, #tech #music #travel, #fashion #travel, #fitness #lifestyle, #foodie #fashion #fun, #tech #fitness #lifestyle, #fashion #fun #fitness, #tech #foodie, #travel #reels, #fashion #love, #music #fashion #travel, #travel #foodie, #fun #fashion #music, #fitness #love #travel, #fun #travel #fitness, #fun #foodie, #fashion #lifestyle #foodie, #love #music #lifestyle, #love #music #tech, #fun #tech #love, #music #travel, #lifestyle #fashion, #fitness #music #reels, #tech #foodie #love, #lifestyle #fashion #foodie, #lifestyle #foodie, #fun #reels #lifestyle, #travel #foodie #fun, #music #reels #travel, #fitness #foodie #reels, #music #lifestyle #fashion, #love #music #reels, #fitness #love #reels, #fashion #music, #fun #travel, #lifestyle #travel, #fun #reels #travel, #love #fun, #music #lifestyle, #fitness #reels #lifestyle, #fun #tech, #tech #music, #fun #tech #reels, #fun #fashion, #fashion #fun, #fun #love, #travel #lifestyle #fitness, #love #fashion, #fun #lifestyle #fitness, #fitness #foodie #love, #lifestyle #foodie #travel, #fashion #foodie #lifestyle, #foodie #fun, #reels #fitness, #lifestyle #fun, #fitness #foodie #lifestyle, #fun #reels #fitness, #reels #lifestyle #music, #fitness #fun, #fitness #love #fashion, #fun #music, #fashion #reels, #love #lifestyle, #fitness #fashion #foodie, #music #tech #fitness, #love #foodie #fitness, #fitness #fashion, #love #tech #reels, #love #reels #music, #fashion #tech, #reels #foodie, #travel #tech #music, #fun #reels #music, #foodie #fitness #music, #foodie #tech, #foodie #tech #travel, #travel #fitness, #love #reels, #foodie #music, #foodie #reels, #love #fun #lifestyle, #music #reels #lifestyle, #fashion #love #travel, #lifestyle #travel #love, #travel #tech #reels, #reels #love #tech, #fun #reels #foodie, #music #reels #fun, #music #tech, #lifestyle #fitness #tech, #fun #foodie #fitness, #love #fun #reels, #fitness #reels, #tech #fun #fitness, #music #tech #foodie, #love #travel #lifestyle, #love #reels #tech, #fun #reels #fashion, #fun #fitness #lifestyle, #reels #fun #music, #tech #reels #travel, #fashion #foodie #reels, #travel #tech, #fun #foodie #fashion, #music #fun #fashion, #reels #music #travel, #foodie #fitness #love, #travel #love, #fun #tech #music, #fun #fitness #reels, #tech #fitness #reels, #love #reels #lifestyle, #travel #reels #love, #fun #love #reels, #love #lifestyle #travel, #fun #love #travel, #love #tech #foodie, #travel #love #reels, #fashion #foodie #fun, #foodie #reels #fashion, #love #fun #fashion, #foodie #reels #love, #fun #foodie #tech, #tech #fun #reels, #travel #fashion, #fashion #travel #fun, #lifestyle #travel #music, #fitness #lifestyle #fashion, #travel #tech #lifestyle, #fun #music #foodie, #foodie #reels #music, #music #fitness, #travel #music #love, #fun #lifestyle, #lifestyle #tech, #fashion #fun #love, #music #fitness #fun, #reels #fun, #music #fashion #foodie, #travel #love #music, #reels #fitness #foodie, #music #fashion, #fitness #fun #travel, #love #travel #tech, #travel #foodie #fitness, #tech #fashion, #lifestyle #reels, #lifestyle #reels #love, #fitness #music #fashion, #travel #fun #lifestyle, #fun #lifestyle #music, #foodie #fun #love, #fashion #fitness #lifestyle, #foodie #music #fitness, #tech #foodie #lifestyle, #lifestyle #fashion #music, #travel #fashion #foodie, #foodie #music #fun, #travel #reels #fitness, #tech #travel #reels, #foodie #music #tech, #reels #lifestyle #tech, #lifestyle #travel #fashion, #fun #love #music, #lifestyle #tech #fashion, #tech #fashion #love, #fun #tech #foodie, #fashion #tech #foodie, #fun #music #fashion, #tech #fun #lifestyle, #lifestyle #tech #reels, #love #reels #fitness, #lifestyle #reels #music, #fun #tech #fitness, #tech #love #travel, #reels #fashion #foodie, #music #foodie #love, #reels #music, #fashion #fitness #fun, #lifestyle #music #fun, #lifestyle #reels #foodie, #music #travel #fitness, #tech #love #fun, #fashion #foodie #travel, #fashion #tech #travel, #tech #reels #music, #tech #lifestyle #foodie, #reels #travel #love, #fashion #love #foodie, #reels #fun #fashion, #reels #fashion #love, #tech #music #love, #reels #travel #tech, #fashion #lifestyle #fun, #love #fitness #foodie, #foodie #love #music, #reels #fitness #love, #tech #lifestyle, #lifestyle #fashion #reels, #tech #foodie #music, #fun #lifestyle #foodie, #music #fashion #tech, #lifestyle #tech #music, #love #foodie #lifestyle, #music #foodie #tech, #lifestyle #fashion #travel, #tech #fashion #music, #fashion #fun #tech, #fashion #travel #music, #fashion #fun #lifestyle, #fitness #fashion #love, #reels #music #love, #lifestyle #foodie #tech, #music #fun #travel, #love #fashion #reels, #lifestyle #love #reels, #love #travel #reels, #travel #reels #tech, #lifestyle #fun #tech, #fitness #travel #foodie, #fitness #fun #reels, #travel #tech #fitness, #fashion #reels #fun, #fashion #music #lifestyle, #love #fitness #lifestyle, #love #lifestyle #foodie, #music #fun #lifestyle, #foodie #fashion #reels, #lifestyle #fitness #music, #reels #lifestyle #fitness, #travel #tech #fun, #love #travel #music, #music #lifestyle #reels, #love #tech #travel, #fashion #love #fitness, #fun #lifestyle #fashion, #foodie #tech #music, #fashion #fitness, #fashion #fitness #travel, #music #love #foodie, #lifestyle #fashion #fun, #music #reels #fitness, #music #fitness #tech, #reels #foodie #fitness, #reels #travel #lifestyle, #love #travel, #fitness #foodie #travel, #travel #foodie #reels, #fun #music #tech, #fitness #travel #music, #travel #fitness #music, #travel #reels #lifestyle, #fitness #travel #tech, #love #fitness #fashion, #lifestyle #fashion #fitness, #lifestyle #tech #fun, #reels #travel #fashion, #fun #lifestyle #tech, #reels #fitness #music, #fitness #travel #love, #music #fitness #reels, #fitness #music, #reels #lifestyle #foodie, #reels #fashion #fitness, #lifestyle #fun #love, #fitness #reels #fashion, #music #reels #tech, #travel #music #lifestyle, #reels #fashion #travel, #love #fashion #lifestyle, #fitness #love #foodie, #tech #foodie #reels, #fashion #travel #foodie, #tech #fun, #tech #fun #fashion, #music #fun #foodie, #lifestyle #fitness #reels, #reels #fitness #fashion, #music #tech #travel, #reels #fitness #lifestyle, #reels #tech #love, #tech #fun #music, #music #lifestyle #fitness, #reels #fashion #lifestyle, #tech #music #lifestyle, #tech #lifestyle #fun, #foodie #lifestyle #tech, #foodie #love, #reels #music #fashion, #tech #love #foodie, #tech #fashion #foodie, #tech #reels #love, #reels #fun #lifestyle, #travel #fitness #love, #reels #music #foodie, #foodie #love #fashion, #tech #fitness #music, #music #tech #fashion, #love #lifestyle #music, #foodie #tech #fun, #tech #lifestyle #fitness, #fun #lifestyle #reels, #reels #travel #foodie, #love #tech #lifestyle, #tech #travel #fun, #love #fitness #fun, #foodie #lifestyle #travel, #tech #reels #foodie, #lifestyle #love #travel, #love #fitness #music, #travel #fashion #music, #fun #fashion #tech, #foodie #travel, #love #music #fun, #music #lifestyle #tech, #fashion #fun #foodie, #tech #foodie #travel, #tech #travel #lifestyle, #love #tech #fashion, #foodie #travel #fashion, #lifestyle #foodie #reels, #tech #fashion #lifestyle, #fun #fitness #fashion, #travel #fun #foodie, #love #fitness #reels, #fashion #travel #lifestyle, #love #foodie #travel, #fun #foodie #travel, #fashion #lifestyle, #lifestyle #travel #fitness, #fitness #fashion #fun, #music #fitness #foodie, #lifestyle #love #foodie, #fun #tech #fashion, #lifestyle #fitness #love, #fashion #fitness #tech, #fashion #lifestyle #travel, #fashion #tech #fitness, #fitness #travel #reels, #fitness #tech #fashion, #tech #fashion #travel, #tech #foodie #fashion, #reels #fashion #tech, #music #fashion #fitness, #lifestyle #fun #travel, #foodie #fitness #fashion, #fashion #reels #travel, #foodie #fashion #love, #fitness #tech #reels, #travel #fun #tech, #fun #tech #travel, #love #foodie #reels, #love #foodie #fun, #travel #tech #foodie, #fun #fitness #travel, #travel #music #tech, #love #fashion #foodie, #reels #lifestyle #travel, #reels #love #fashion, #music #fashion #lifestyle, #foodie #love #travel, #fitness #lifestyle #music, #travel #lifestyle #reels, #love #lifestyle #fun, #lifestyle #love #music, #foodie #reels #lifestyle, #fitness #travel #fun, #reels #love #music, #travel #fitness #fashion, #fashion #music #love, #love #fun #travel, #fitness #fashion #travel, #music #fashion #fun, #tech #fashion #reels, #travel #foodie #lifestyle, #music #love #tech, #lifestyle #foodie #love, #reels #tech #foodie, #foodie #lifestyle #love, #fitness #reels #love, #foodie #fashion #music, #music #fitness #fashion, #music #travel #foodie, #lifestyle #love #fitness, #reels #fashion #music, #lifestyle #reels #fashion, #reels #foodie #music, #fitness #travel #fashion, #fitness #lifestyle #foodie, #travel #music #fun, #music #love #fashion, #music #fitness #lifestyle, #love #fashion #tech, #tech #music #fashion, #tech #travel, #love #fitness #travel, #love #travel #fun, #travel #lifestyle #love, #love #travel #fashion, #fashion #music #fitness, #fashion #lifestyle #music, #foodie #music #travel, #foodie #fashion #lifestyle, #fun #music #love, #tech #love #fashion, #music #tech #lifestyle, #fun #love #fashion, #foodie #tech #lifestyle, #travel #fun #fitness, #fitness #tech #music, #fashion #fun #reels, #tech #reels #lifestyle, #love #fitness #tech, #fitness #fun #fashion, #music #travel #tech, #music #fun #tech, #foodie #tech #reels, #fun #music #lifestyle, #music #foodie #travel, #foodie #fitness #reels, #tech #foodie #fitness, #fun #fashion #travel, #travel #foodie #tech, #music #love #fitness, #travel #fashion #fitness, #travel #foodie #music, #love #music #fashion, #fitness #reels #fun, #travel #love #tech, #travel #love #fitness, #fashion #foodie #tech, #fitness #love #lifestyle, #reels #travel #music, #tech #fitness #foodie, #fashion #reels #love, #love #fashion #travel, #travel #lifestyle #fun, #tech #foodie #fun, #reels #fun #love, #reels #lifestyle #love, #reels #love #lifestyle, #travel #fitness #foodie, #travel #fitness #reels, #music #lifestyle #foodie, #foodie #fun #fitness, #reels #tech #fashion, #fashion #reels #fitness, #fashion #lifestyle #reels, #love #fashion #fun, #fashion #foodie #music, #foodie #travel #tech, #fun #reels #love, #reels #foodie #lifestyle, #travel #fashion #fun, #travel #foodie #love, #foodie #lifestyle #fitness, #fun #fitness #music, #fitness #tech #fun, #tech #music #reels, #fun #fashion #fitness, #travel #love #lifestyle, #fitness #foodie #fashion, #lifestyle #travel #fun, #travel #fashion #tech, #lifestyle #music #fitness, #reels #tech #lifestyle, #foodie #love #reels, #music #love #reels, #lifestyle #fitness #fun, #foodie #tech #fashion, #fitness #lifestyle #travel, #fashion #fun #travel, #music #tech #reels, #music #tech #fun, #reels #lifestyle #fun, #music #foodie #reels, #lifestyle #love #fun, #fashion #love #lifestyle, #reels #music #lifestyle, #fun #lifestyle #travel, #fitness #travel #lifestyle, #lifestyle #travel #tech, #fashion #music #travel, #travel #love #fun, #tech #fitness #travel, #fitness #fashion #lifestyle, #fitness #tech #foodie, #foodie #reels #tech, #foodie #fun #fashion, #fashion #love #music, #travel #lifestyle #fashion, #fashion #fun #music, #tech #lifestyle #travel, #tech #reels #fun, #reels #foodie #tech, #foodie #music #lifestyle, #travel #fashion #lifestyle, #tech #travel #love, #tech #lifestyle #reels, #fitness #reels #tech, #reels #tech #fitness, #fashion #travel #love, #travel #foodie #fashion, #lifestyle #fun #reels, #fitness #foodie #music, #lifestyle #tech #foodie, #tech #love #music, #fun #fitness #foodie, #love #reels #travel, #fashion #reels #foodie, #lifestyle #fitness #foodie, #travel #fitness #tech, #travel #love #foodie, #foodie #lifestyle #music, #tech #reels #fitness, #reels #fashion #fun, #lifestyle #travel #reels, #travel #music #fashion, #fashion #love #reels, #fitness #music #lifestyle, #lifestyle #music #foodie, #love #travel #foodie, #tech #fitness #love, #music #travel #reels, #fashion #lifestyle #tech, #reels #fitness #fun, #reels #foodie #fun, #fashion #tech #love, #travel #fun #love, #travel #tech #fashion, #love #foodie #music, #fashion #travel #reels, #fun #fashion #foodie, #lifestyle #foodie #fashion, #love #fun #music, #tech #love #fitness, #travel #reels #fashion, #love #music #foodie, #reels #tech #travel, #fun #love #tech, #music #fun #reels, #fitness #lifestyle #love, #fitness #fun #tech, #fun #love #foodie, #travel #tech #love, #foodie #fashion #tech, #foodie #fashion #fitness, #foodie #travel #lifestyle, #fun #travel #fashion, #lifestyle #music #love, #foodie #love #fun, #fitness #fashion #reels, #foodie #travel #reels, #music #foodie #lifestyle, #fun #fitness #love, #tech #travel #music, #fun #music #fitness, #lifestyle #fitness #fashion, #reels #love #foodie, #music #foodie #fitness, #lifestyle #foodie #fitness, #music #love #travel, #foodie #love #lifestyle, #music #love #fun, #fashion #lifestyle #love, #reels #love #fitness, #fashion #lifestyle #fitness, #reels #foodie #fashion, #travel #love #fashion, #fun #foodie #love, #fun #foodie #music, #fashion #fitness #foodie, #foodie #fitness #tech, #fashion #love #tech, #lifestyle #tech #travel, #travel #fun #fashion, #fitness #lifestyle #reels, #fitness #tech #lifestyle, #fashion #music #reels, #foodie #love #fitness, #lifestyle #music #reels, #travel #lifestyle #tech, #lifestyle #reels #travel, #travel #music #foodie, #fitness #lifestyle #fun, #reels #fun #fitness, #foodie #fun #reels, #lifestyle #foodie #fun, #tech #travel #foodie, #music #fun #love, #lifestyle #fashion #tech, #fun #love #lifestyle, #reels #music #fun, #fitness #tech #travel, #foodie #lifestyle #fun, #love #reels #foodie, #fashion #tech #lifestyle, #tech #music #fitness, #love #lifestyle #fitness, #foodie #reels #fun, #music #fitness #travel, #travel #fun #reels, #fitness #fashion #tech, #fun #reels #tech, #tech #lifestyle #music, #reels #travel #fun, #foodie #fun #travel, #fitness #music #foodie, #reels #tech #music, #tech #fashion #fun, #fitness #fun #lifestyle, #lifestyle #music #fashion, #lifestyle #fashion #love, #music #love #lifestyle, #fashion #tech #fun, #fitness #fun #music, #love #reels #fun, #fashion #travel #fitness, #fitness #lifestyle #tech, #tech #reels #fashion, #travel #fitness #lifestyle, #music #reels #foodie, #foodie #fun #music, #fashion #travel #tech, #tech #music #fun, #tech #fashion #fitness, #foodie #fitness #fun, #lifestyle #music #travel, #love #fun #foodie, #lifestyle #love #tech, #love #lifestyle #fashion, #music #fashion #love, #love #foodie #tech, #music #reels #fashion, #love #tech #fitness, #fitness #love #tech, #travel #reels #music, #fitness #music #tech, #fun #travel #reels, #fun #foodie #lifestyle, #fitness #fashion #music, #music #lifestyle #fun, #music #foodie #fashion, #music #fitness #love, #love #fun #fitness, #fashion #reels #tech, #fun #travel #music, #lifestyle #fun #fitness, #foodie #reels #fitness, #lifestyle #fitness #travel, #foodie #fun #tech, #tech #lifestyle #love, #foodie #music #reels, #fitness #foodie #tech, #fashion #music #foodie, #fitness #tech #love, #reels #fun #travel, #fitness #music #fun, #foodie #fashion #travel, #fashion #love #fun, #tech #fun #love, #love #fashion #music, #foodie #travel #music, #fun #music #reels, #reels #fun #foodie, #love #lifestyle #tech, #love #tech #music, #fun #foodie #reels, #fitness #reels #travel, #fun #travel #lifestyle, #foodie #reels #travel, #fun #tech #lifestyle, #tech #lifestyle #fashion, #reels #lifestyle #fashion, #reels #foodie #love, #love #foodie #fashion, #fashion #music #tech, #music #lifestyle #travel, #lifestyle #reels #tech, #foodie #lifestyle #fashion

3. CATEGORY FREQUENCY DISTRIBUTION - value_counts()

GENDER - CATEGORY FREQUENCY

COUNTRY - CATEGORY FREQUENCY

POST_TYPE - CATEGORY FREQUENCY

POST_CATEGORY - CATEGORY FREQUENCY

DEVICE_TYPE - CATEGORY FREQUENCY

SENTIMENT - CATEGORY FREQUENCY

HASHTAGS - CATEGORY FREQUENCY

====================================================================================================
                      CATEGORICAL ANALYSIS SUMMARY
====================================================================================================
Total Categorical Columns : 7
Total Dataset Records     : 5000
Total Missing Values      : 0
Analysis Status           : Successfully Completed
====================================================================================================
```

Create a correlation matrix for numeric fields.

**Notebook output:**

```text
CORRELATION MATRIX

age  likes  comments  shares  watch_time_sec  \
age               1.00  -0.04     -0.01    0.01            0.01   
likes            -0.04   1.00     -0.02    0.00            0.01   
comments         -0.01  -0.02      1.00    0.01           -0.02   
shares            0.01   0.00      0.01    1.00            0.01   
watch_time_sec    0.01   0.01     -0.02    0.01            1.00   
impression_count  0.01   0.01     -0.01   -0.01           -0.00   
follower_count   -0.02  -0.02     -0.01   -0.01            0.00   
engagement_rate   0.01   0.09      0.00    0.02           -0.00   

                  impression_count  follower_count  engagement_rate  
age                           0.01           -0.02             0.01  
likes                         0.01           -0.02             0.09  
comments                     -0.01           -0.01             0.00  
shares                       -0.01           -0.01             0.02  
watch_time_sec               -0.00            0.00            -0.00  
impression_count              1.00           -0.02            -0.23  
follower_count               -0.02            1.00             0.00  
engagement_rate              -0.23            0.00             1.00

<Figure size 1200x800 with 2 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_01_cell_34.png)

Use groupby() to summarize metrics (e.g., avg likes by post type, impressions by country).

**Notebook output:**

```text
ENGAGEMENT METRICS BY POST TYPE

post_type  Total_Posts  Average_Likes  Average_Comments  Average_Shares  \
0     image         1247       10104.87           1525.24         1019.29   
1      reel         1283       10037.80           1504.19          982.04   
2      text         1245       10100.15           1499.11         1013.99   
3     video         1225       10188.60           1479.16          996.83   

   Average_Engagement_Rate  
0                     0.90  
1                     0.78  
2                     1.06  
3                     1.12

IMPRESSION METRICS BY COUNTRY

country  Total_Impressions  Average_Impressions  Total_Posts
5      india           28067377             52462.39          535
9        usa           25683200             51263.87          501
3     france           25656926             51727.67          496
8         uk           25201861             51119.39          493
2     canada           24984716             48703.15          513
1     brazil           24793360             49193.17          504
7        uae           24610992             48928.41          503
0  australia           23834767             48346.38          493
4    germany           23816649             48605.41          490
6      japan           23418816             49616.14          472
```

**Task 4 — Data Wrangling**

Use merge, concat, or join if combining DataFrames.

**Notebook output:**

```text
MERGED DATAFRAME

post_id post_type post_category    likes  comments  shares
0   496713     image       fitness   7011.0     354.0  1157.0
1   157326      reel          food  11750.0    2606.0  1807.0
2   109864      text          food   4862.0     344.0   955.0
3   848877      text       fitness   5350.0    1083.0  1049.0
4   449706     image       fitness  12682.0    2735.0  1300.0

Original DataFrame Shape: (5000, 20)
Merged DataFrame Shape: (5000, 6)

Missing Values in Merged DataFrame:

post_id          0
post_type        0
post_category    0
likes            0
comments         0
shares           0
dtype: int64
```

Create new fields such as engagement_score, log-transformed metrics (optional), and hashtag count.

**Notebook output:**

```text
NEWLY CREATED FEATURES

likes  comments  shares  engagement_score  log_likes  log_comments  \
0   7011.0     354.0  1157.0            8522.0   8.855378      5.872118   
1  11750.0    2606.0  1807.0           16163.0   9.371694      7.865955   
2   4862.0     344.0   955.0            6161.0   8.489411      5.843544   
3   5350.0    1083.0  1049.0            7482.0   8.585039      6.988413   
4  12682.0    2735.0  1300.0           16717.0   9.448018      7.914252   
5  12535.0    1790.0    99.0           14424.0   9.436360      7.490529   
6  11703.0    2276.0  1465.0           15444.0   9.367686      7.730614   
7   9611.0     146.0   424.0           10181.0   9.170768      4.990433   
8  10105.5    2379.0  1897.0           14381.5   9.220934      7.774856   
9  14106.0    2480.0  1053.0           17639.0   9.554426      7.816417   

   log_shares  log_impressions                 hashtags  hashtag_count  
0    7.054450        10.706632    #foodie #travel #love              3  
1    7.499977        11.292491                 #fitness              1  
2    6.862758        10.711280                  #foodie              1  
3    6.956545        11.162744      #music #foodie #fun              3  
4    7.170888         8.702843                  #travel              1  
5    4.605170        10.122382                 #fitness              1  
6    7.290293        11.475514                   #music              1  
7    6.052089        11.133815  #travel #music #fitness              3  
8    7.548556        10.499132     #music #fun #fitness              3  
9    6.960348        11.384785         #lifestyle #love              2

SUMMARY OF NEW FEATURES

engagement_score  log_likes  log_comments  log_shares  log_impressions  \
count           5000.00    5000.00       5000.00     5000.00          5000.00   
mean           12611.95       8.93          7.02        6.61            10.52   
std             5782.06       0.96          0.98        0.98             0.98   
min              193.00       2.40          0.00        0.00             4.66   
25%             7807.00       8.56          6.68        6.24            10.13   
50%            12551.75       9.22          7.31        6.92            10.82   
75%            17478.25       9.61          7.71        7.30            11.22   
max            24680.00       9.90          8.01        7.60            11.51   

       hashtag_count  
count        5000.00  
mean            2.00  
std             0.81  
min             1.00  
25%             1.00  
50%             2.00  
75%             3.00  
max             3.00
```

Perform groupby summaries by post_type, country, and sentiment.

**Notebook output:**

```text
SOCIAL MEDIA ENGAGEMENT SUMMARY BY POST TYPE, COUNTRY AND SENTIMENT

post_type    country sentiment  Total_Posts  Total_Likes  Average_Likes  \
77       text      india  positive           77     813486.0       10564.75   
113     video        uae  positive           72     779590.5       10827.65   
74       text    germany  positive           73     788083.5       10795.66   
47       reel      india  positive           79     772252.0        9775.34   
5       image     brazil  positive           75     771273.0       10283.64   
..        ...        ...       ...          ...          ...            ...   
81       text        uae  negative           18     177711.0        9872.83   
27      image        usa  negative           17     175171.0       10304.18   
3       image     brazil  negative           20     151187.0        7559.35   
0       image  australia  negative           19     152116.5        8006.13   
102     video    germany  negative           16     151389.5        9461.84   

     Average_Comments  Average_Shares  Total_Engagement  \
77            1528.42         1161.36         1020599.0   
113           1639.28         1000.25          969636.5   
74            1501.53          972.97          968722.5   
47            1437.44         1045.20          968381.0   
5             1561.87          989.16          962600.0   
..                ...             ...               ...   
81            1683.39         1078.78          227430.0   
27            1112.29         1011.12          211269.0   
3             1649.40         1010.05          204376.0   
0             1082.05          994.58          191572.5   
102           1380.19         1043.75          190172.5   

     Average_Engagement_Score  Average_Engagement_Rate  Total_Impressions  \
77                   13254.53                     0.44            4020572   
113                  13467.17                     1.68            3390938   
74                   13270.17                     0.73            3483408   
47                   12257.99                     0.47            4084059   
5                    12834.67                     0.83            3909518   
..                        ...                      ...                ...   
81                   12635.00                     0.32             864467   
27                   12427.59                     0.51             796775   
3                    10218.80                     0.41             974959   
0                    10082.76                     0.48             805331   
102                  11885.78                     0.82             657612   

     Average_Hashtags  
77               1.97  
113              2.10  
74               2.01  
47               2.08  
5                2.11  
..                ...  
81               2.00  
27               2.35  
3                2.00  
0                2.16  
102              2.12  

[120 rows x 13 columns]

Total Grouped Combinations: 120
```

**Task 5 — Statistical Analysis**

Compute descriptive stats for “likes, comments, shares, watch_time, engagement_rate, followers” columns:

Mean, median, mode

**Notebook output:**

```text
MEAN, MEDIAN AND MODE OF NUMERICAL FIELDS

Mean     Median       Mode
age                   38.44      38.00      38.00
likes              10107.00   10105.50   10105.50
comments            1502.04    1497.00    1497.00
shares              1002.91    1012.00    1012.00
watch_time_sec      4014.50    4034.50     916.00
impression_count   50013.73   49934.50   24207.00
follower_count    393698.22  388982.00  497502.00
engagement_rate        0.96       0.25       0.01
```

Standard deviation, variance

**Notebook output:**

```text
STANDARD DEVIATION AND VARIANCE

Standard Deviation      Variance
age                            14.69  2.157100e+02
likes                        5702.29  3.251615e+07
comments                      856.39  7.334095e+05
shares                        570.86  3.258757e+05
watch_time_sec               2308.10  5.327309e+06
impression_count            28844.94  8.320305e+08
follower_count             230927.88  5.332769e+10
engagement_rate                 5.32  2.828000e+01
```

Percentiles

**Notebook output:**

```text
PERCENTILE ANALYSIS OF NUMERICAL FIELDS

age     likes  comments   shares  watch_time_sec  \
25th Percentile (Q1)      26.0   5235.00    792.00   511.00         2017.75   
50th Percentile (Median)  38.0  10105.50   1497.00  1012.00         4034.50   
75th Percentile (Q3)      51.0  14959.00   2235.25  1483.00         6020.25   
90th Percentile           59.0  18016.30   2695.10  1795.10         7212.10   
95th Percentile           62.0  19097.05   2861.00  1901.05         7577.05   

                          impression_count  follower_count  engagement_rate  
25th Percentile (Q1)              24988.25       194480.00             0.15  
50th Percentile (Median)          49934.50       388982.00             0.25  
75th Percentile (Q3)              74662.25       589744.25             0.50  
90th Percentile                   90554.20       717755.90             1.20  
95th Percentile                   94994.35       760174.35             2.33
```

(Optional) Skewness and kurtosis

**Notebook output:**

```text
SKEWNESS AND KURTOSIS ANALYSIS

Skewness  Kurtosis
age                  0.024    -1.133
likes               -0.007    -1.150
comments             0.004    -1.144
shares              -0.015    -1.147
watch_time_sec      -0.018    -1.196
impression_count     0.015    -1.198
follower_count       0.041    -1.189
engagement_rate     18.781   482.992
```

**Task 6 — Data Visualization (Min. 8 Plots Required)**

**Matplotlib**

**Scatter:** likes vs impressions

**Notebook output:**

```text
<Figure size 1000x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_02_cell_52.png)

**Line:** daily engagement trend

**Notebook output:**

```text
<Figure size 1400x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_03_cell_54.png)

**Bar:** posts by category

**Notebook output:**

```text
<Figure size 1000x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_04_cell_56.png)

**Pie:** gender distribution

**Notebook output:**

```text
<Figure size 800x800 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_05_cell_58.png)

**Histogram:** age

**Notebook output:**

```text
<Figure size 1000x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_06_cell_60.png)

**Box:** engagement rate

**Notebook output:**

```text
<Figure size 900x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_07_cell_62.png)

**Seaborn**

**Count plot:** post type

**Notebook output:**

```text
<Figure size 900x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_08_cell_64.png)

**Bar plot:** avg likes by category

**Notebook output:**

```text
<Figure size 1100x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_09_cell_66.png)

**Violin:** followers vs sentiment

**Notebook output:**

```text
<Figure size 1000x600 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_10_cell_68.png)

**Pair plot:** numeric features

**Notebook output:**

```text
<Figure size 1500x1500 with 27 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_11_cell_70.png)

**Heatmap:** correlation matrix

**Notebook output:**

```text
<Figure size 1200x800 with 2 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_12_cell_72.png)

**Swarm plot:** engagement vs device

**Notebook output:**

```text
<Figure size 1400x800 with 1 Axes>
```

**Visualization output — Notebook visualization:**

![Notebook visualization](visualizations/visualization_13_cell_74.png)

**Plotly (Interactive)**

Interactive line chart/bar chart/bubble/scatter chart

**Notebook output:** No saved textual or image output is recorded for this cell.

**Final Insights should include the following analysis**

**Content Performance**

Which post types have the highest engagement?

**Notebook output:**

```text
CONTENT PERFORMANCE BY POST TYPE

post_type  Total_Posts  Average_Likes  Average_Comments  Average_Shares  \
3     video         1225       10188.60           1479.16          996.83   
0     image         1247       10104.87           1525.24         1019.29   
2      text         1245       10100.15           1499.11         1013.99   
1      reel         1283       10037.80           1504.19          982.04   

   Average_Engagement_Rate  Average_Engagement_Score  
3                     1.12                  12664.59  
0                     0.90                  12649.39  
2                     1.06                  12613.24  
1                     0.78                  12524.03

HIGHEST ENGAGEMENT POST TYPE:
Post Type: video
Average Engagement Score: 12664.59
Average Engagement Rate: 1.12
```

Best-performing content category?

**Notebook output:**

```text
CONTENT CATEGORY PERFORMANCE

post_category  Total_Posts  Average_Likes  Average_Comments  Average_Shares  \
5         music          635       10205.75           1558.71         1024.09   
3          food          593       10225.52           1510.88         1002.80   
6          tech          665       10171.57           1505.55         1009.37   
7        travel          600       10196.30           1485.95          968.31   
4     lifestyle          607       10180.56           1467.84          991.14   
0     education          631       10126.49           1455.34          996.45   
2       fitness          675        9914.60           1501.14         1042.05   
1       fashion          594        9843.36           1530.54          982.52   

   Average_Engagement_Rate  Average_Engagement_Score  
5                     0.89                  12788.55  
3                     1.36                  12739.20  
6                     1.16                  12686.49  
7                     0.70                  12650.56  
4                     1.09                  12639.54  
0                     0.84                  12578.27  
2                     0.87                  12457.79  
1                     0.81                  12356.42

BEST-PERFORMING CONTENT CATEGORY:
Category: music
Average Engagement Score: 12788.55
Average Engagement Rate: 0.89
```

Which countries have the highest average engagement rate?

**Notebook output:**

```text
AVERAGE ENGAGEMENT RATE BY COUNTRY

country  Total_Posts  Average_Engagement_Rate  Average_Likes  \
1     brazil          504                     1.54        9886.69   
0  australia          493                     1.32       10294.12   
3     france          496                     1.15       10372.88   
7        uae          503                     1.11       10227.49   
2     canada          513                     0.92       10063.07   
8         uk          493                     0.85        9935.65   
6      japan          472                     0.77       10088.86   
4    germany          490                     0.76       10130.46   
5      india          535                     0.66        9962.47   
9        usa          501                     0.58       10122.36   

   Average_Comments  Average_Shares  
1           1490.43         1008.86  
0           1485.80         1029.69  
3           1478.70         1051.81  
7           1541.21          989.08  
2           1546.58          996.25  
8           1463.04          985.68  
6           1530.43          959.35  
4           1531.83          973.38  
5           1494.92         1035.32  
9           1457.96          995.14

COUNTRY WITH HIGHEST AVERAGE ENGAGEMENT RATE:
Country: brazil
Average Engagement Rate: 1.54
```

**User Trends**

How age affects engagement

**Notebook output:**

```text
AGE GROUP ENGAGEMENT ANALYSIS

Age_Group  Total_Records  Unique_Users  Average_Likes  Average_Comments  \
4     46-55            919           917        9841.26           1514.67   
1     18-25            742           741       10140.00           1477.22   
2     26-35            981           974       10240.39           1535.18   
0  Below 18            448           446       10616.75           1494.63   
3     36-45           1076          1068       10220.46           1505.25   
5  Above 55            834           831        9793.34           1471.07   

   Average_Shares  Average_Engagement_Rate  
4         1017.56                     1.41  
1          990.93                     1.04  
2          993.13                     0.87  
0          993.38                     0.86  
3         1015.87                     0.86  
5          997.33                     0.71

HIGHEST ENGAGEMENT AGE GROUP:
Age Group: 46-55
Average Engagement Rate: 1.41
```

Performance difference for verified accounts

**Notebook output:**

```text
VERIFIED VS NON-VERIFIED ACCOUNT PERFORMANCE

Total_Posts  Average_Likes  Average_Comments  Average_Shares  \
0         4517       10137.20           1505.51         1001.60   
1          483        9824.53           1469.57         1015.17   

   Average_Engagement_Rate  Average_Impressions  Average_Followers  \
0                     0.95             49935.29          395042.84   
1                     1.05             50747.34          381123.45   

  Account_Status  
0   Non-Verified  
1       Verified

HIGHER ENGAGEMENT ACCOUNT GROUP:
Account Status: Verified
Average Engagement Rate: 1.05
```

**Behavioral Insights**

Best time of day for impressions

**Notebook output:**

```text
POSTING TIME DATA AVAILABILITY

Sample posted_at values:

posted_at
0 2022-12-17
1 2023-06-02
2 2023-05-07
3 2023-02-12
4 2023-05-23

Data Type: datetime64[ns]

Records with 00:00:00 timestamp: 5000
Total Records: 5000

TIME-OF-DAY ANALYSIS NOT POSSIBLE
The dataset contains date information only and does not provide actual posting hours or minutes.
Therefore, the best posting time for impressions cannot be identified using the available dataset.
```

Device type impact on watch time

**Notebook output:**

```text
DEVICE TYPE IMPACT ON WATCH TIME

device_type  Total_Posts  Average_Watch_Time  Total_Watch_Time  \
1      mobile         1684             4087.83           6883907   
2      tablet         1658             3979.74           6598403   
0     desktop         1658             3974.79           6590206   

   Average_Impressions  Average_Engagement_Rate  
1             49516.95                     1.12  
2             49597.97                     0.80  
0             50934.07                     0.96

DEVICE WITH HIGHEST AVERAGE WATCH TIME:
Device Type: mobile
Average Watch Time (Seconds): 4087.83
```

**Sentiment Analysis**

Which sentiment performs best

**Notebook output:**

```text
ENGAGEMENT PERFORMANCE BY SENTIMENT

sentiment  Total_Posts  Average_Likes  Average_Comments  Average_Shares  \
0  negative          960       10208.10           1516.09         1007.31   
1   neutral         1527        9923.19           1528.40          996.57   
2  positive         2513       10180.06           1480.65         1005.09   

   Average_Engagement_Rate  Average_Impressions  Average_Engagement_Score  
0                     1.04             50191.96                  12731.50  
1                     0.99             49515.97                  12448.16  
2                     0.92             50248.11                  12665.80

BEST-PERFORMING SENTIMENT:
Sentiment: negative
Average Engagement Rate: 1.04
```

Behavior of negative/neutral sentiment posts

**Notebook output:**

```text
NEGATIVE AND NEUTRAL SENTIMENT POST BEHAVIOUR

sentiment  Total_Posts  Average_Likes  Average_Comments  Average_Shares  \
0  negative          960       10208.10           1516.09         1007.31   
1   neutral         1527        9923.19           1528.40          996.57   

   Average_Impressions  Average_Watch_Time  Average_Engagement_Rate  \
0             50191.96             4054.64                     1.04   
1             49515.97             4031.82                     0.99   

   Average_Engagement_Score  
0                  12731.50  
1                  12448.16

HIGHER ENGAGEMENT SENTIMENT:
Sentiment: negative
Average Engagement Rate: 1.04
```

## Visualization notes

- Embedded chart images extracted from saved notebook outputs: **13**.
- The Plotly interactive chart is best viewed by opening the original Jupyter Notebook because its interactivity is not preserved as a static Markdown image.
- If a chart cell has no saved output, run that cell in Jupyter to generate it.
