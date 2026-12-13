# Survey Feedback Analyzer

## Python Fundamentals -- Module End Assignment

## Project Overview

The **Survey Feedback Analyzer** is a Python fundamentals project for
analyzing written survey feedback. It stores feedback entries in a
dictionary of lists, accepts additional responses, cleans the text,
counts selected words, and generates summary insights.

The project follows the five steps in the assignment.

**Google folder link : [Google Colab](https://drive.google.com/drive/folders/1hXvTGaHSJNsdjnM7IPuOXWwy337J5Oaq?usp=sharing)**

## Step 1: Preloaded Feedbacks

The program starts with 10 preloaded feedback records in the
`feedback_data` dictionary.

The dictionary contains four lists:

-   `S_No` -- feedback serial numbers
-   `Name` -- respondent names
-   `Feedback` -- written feedback
-   `Rating` -- ratings from the respondents

## Step 2: Add More Feedbacks

The program asks how many additional feedback records the user wants to
enter. For each record, it collects:

-   Name
-   Written feedback
-   Rating (1--5)

The next serial number is generated using:

``` python
s_no = len(feedback_data['S_No']) + 1
```

The new values are appended to their respective lists in
`feedback_data`.

### Actual input used in the notebook

The notebook was run with two additional feedback records:

    S_No Name   Written Feedback      Rating
  ------ ------ ------------------- --------
      11 Deva   Very good service          5
      12 Guru   good                       3

After adding these records, the dictionary contains 12 feedback entries.

## Step 3: Text Cleaning

All feedback entries are cleaned using the following operations:

1.  Remove the punctuation characters `.`, `,`, `!`, and `?`.
2.  Replace multiple spaces with a single space.
3.  Remove leading and trailing spaces.
4.  Convert all feedback text to lowercase.

The notebook uses `replace()`, `split()`, `' '.join()`, and `lower()`.

### Actual cleaned feedback output

    S_No Name    Cleaned Feedback                             Rating
  ------ ------- ------------------------------------------ --------
       1 Ravi    very good service                                 5
       2 Meera   poor support not happy                            2
       3 Sam     great experience will come again                  5
       4 Anu     okay okay                                         3
       5 Raj     not bad                                           2
       6 Divya   excellent care excellent staff                    5
       7 Arjun   good food and good ambience                       4
       8 Kiran   poor response and poor handling of issue          1
       9 Leela   satisfied but could be better                     3
      10 Nisha   good support quick service                        4
      11 Deva    very good service                                 5
      12 Guru    good                                              3

## Step 4: Word Count Insights

The function `count_word_in_feedbacks(word)` checks each cleaned
feedback entry and counts how many entries contain the requested whole
word.

The function is used to count `good`, `poor`, and `excellent`.

### Actual notebook output

  Word          Number of feedback entries
  ----------- ----------------------------
  good                                   5
  poor                                   2
  excellent                              1

These are counts of feedback entries containing each word, not the total
number of occurrences of the word.

## Step 5: Final Summary and Insights

### Final feedback data

The cleaned `feedback_data` dictionary is converted into a Pandas
DataFrame and displayed as a table with the columns `S_No`, `Name`,
`Feedback`, and `Rating`.

### Average rating

The notebook calculates the total rating and divides it by the number of
feedback entries.

  Metric                     Actual result
  ------------------------ ---------------
  Total ratings                         42
  Total feedback entries                12
  Average rating                       3.5

### Longest feedback

The longest feedback is identified by counting the words in each cleaned
comment.

  Metric       Actual result
  ------------ ------------------------------------------
  Feedback     poor response and poor handling of issue
  Word count   7

### Unique words

The notebook collects words from all cleaned feedback entries in a
Python set to avoid duplicates, sorts the words alphabetically, and
displays them in a table with serial numbers.

**Actual result: 30 unique words.**

### Feedback sorted by rating

The notebook also sorts feedback entries from highest to lowest rating
using `zip()` and `sorted()`.

The actual sorted output is:

  Name    Cleaned Feedback                             Rating
  ------- ------------------------------------------ --------
  Ravi    very good service                                 5
  Sam     great experience will come again                  5
  Divya   excellent care excellent staff                    5
  Deva    very good service                                 5
  Arjun   good food and good ambience                       4
  Nisha   good support quick service                        4
  Anu     okay okay                                         3
  Leela   satisfied but could be better                     3
  Guru    good                                              3
  Meera   poor support not happy                            2
  Raj     not bad                                           2
  Kiran   poor response and poor handling of issue          1

## Technologies and Python Concepts Used

-   **Python** -- programming language used for the assignment
-   **Google Colab** -- notebook environment used to run the project
-   **Pandas** -- used to display feedback data and unique words in
    tables

Python concepts and methods:

-   Dictionary and lists
-   `input()` and `int()`
-   `for` loops and `if` conditions
-   User-defined functions (`def` and `return`)
-   `append()` and `len()`
-   String methods: `replace()`, `split()`, and `lower()`
-   `' '.join()`
-   `sum()`, `set()`, and `sorted()`
-   `zip()` and `lambda`
