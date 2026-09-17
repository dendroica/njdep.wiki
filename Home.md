# Data Standards

In creating datasets to be used in R, as well as to relate to each other, there are certain considerations that make life easier and also get data into analysis-ready shape!

## Structure
- column names
    - Make them machine readable: use only letters, numbers and _
    - Choose a case and keep naming consistent
    - If there is a name that will be used across datasets, keep the column name identical
        - Level 3 Sub-item (8 spaces)
- make identifier column(s)
    - Often, you will need an identifier to be able to reference a given row of a dataset. This could be just a column where you fill the values with the row number, or it could be whatever unique combination of values separates records in the datasheet
    - If data will be used across different datasets (e.g. 2 spreadsheets that need to be joined) create a unique identifier so you can match them up
- Create a "notes" column if absolutely necessary to add notes beyond the values as they are recorded
- best practice: create a data dictionary where every column is defined, with units, and additional descriptors or notes beyond the machine-ready simpler column names.

## Values
In a given column, the values should mean the same thing across all rows, as well as be the same type. For example, a column representing wind speed should contain only numbers (thus being a numeric type variable) and should be in the same unit for all cells in the column. In other words, the point is for all of the values in a given column to be directly comparable.

1. Choose the most appropriate data type for the column
   - tip: if an identifier is all numbers, it should still be a character string
2. Ensure all values are the same type (i.e. if it's integer, all integers, no labels with units etc. in any cells)