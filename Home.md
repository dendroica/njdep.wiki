# Data Standards

In creating datasets to be used in R, as well as to relate to each other, there are certain considerations that make life easier and also get data into analysis-ready shape! These standards also ensure more interoperability and less potential for code breakage, so wins all around.😊

## Output
All final outputs to be shared should be in CSV, a database (not Access!😺) or an analysis specific file (e.g. *.RData). While Microsoft products may be convenient for data entry or other functions, they are generally bad data storage formats, in that they're platform specific (Windows) and often have complicated value encoding under the hood. Dealing with Excel files in R requires non-native 3rd party plugins to read them. Dealing with Access requires a separate installation of an older version of R(!) and running your script on the command line. (While there are workarounds, I wonder how often they will be available before being deprecated.) The best data formats are the simplest, have strict data representations and/or those that work across platforms. So, a set of separate CSVs is preferable to an Excel workbook with multiple sheets, and so on. (Users can always choose to put them into an Excel workbook for analysis if they prefer, etc.)

## Structure
- column names
    - Make them machine readable: use only letters, numbers and _
    - Choose [a case](https://amydegregorio.com/2020/10/25/programming-case-types/) and keep naming consistent
    - If there is a name that will be used across datasets, keep the column name identical
- make identifier column(s)
    - Often, you will need an identifier to be able to reference a given row of a dataset. This could be just a column where you fill the values with the row number, or it could be whatever unique combination of values separates records in the datasheet
    - If data will be used across different datasets (e.g. 2 spreadsheets that need to be joined) create a unique identifier so you can match them up
- Create a "notes" column if absolutely necessary to add notes beyond the values as they are recorded
- best practice: create a data dictionary where every column is defined, with units, and additional descriptors or notes beyond the machine-ready simpler column names.

## Values
In a given column, the values should mean the same thing across all rows, as well as be the same type. For example, a column representing wind speed should contain only numbers and should be in the same unit for all cells in the column. In other words, the point is for all of the values in a given column to be directly comparable.

1. Choose the most appropriate data type for the column. To do this, think about how the variable will be used in an analysis (e.g. something may often be written out as a fraction, but the most appropriate predictor is numeric)
   - Tip: if an identifier is all numbers, it should still be a character string (which also prevents it from being converted to scientifc notation)
2. Ensure all values are that same type (e.g. if it's integer, all values should be only integers, no labels with units etc. in any cells)
   - 🚨Excel caution: if you choose to use Excel for data entry/manipulation, be aware of how it notoriously changes or encodes variable types (e.g. the infamous date/time problems)
3. Beware of leading/trailing/extra white spaces. These can hide, and cause a change in variable type when read in or cause 2 values to differ unintentionally (e.g. in R, this could accidentally turn into "apple" and "apple " read as 2 separate values)
4. If it's a character string that will be a categorical variable (i.e. groups or effects in an analysis)...
    - Define your categories of interest and apply them such that only the exact values for each category are in the column (for example, if your categories are A, B and C, ONLY use those values and clean the data so that there are no variations, e.g. no "A" "cat A" etc.)
    - Keep letter case identical for each category. Systems like R and others consider different case letters to be different characters