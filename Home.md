# Data Standards & Best Practices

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

## Value Formatting
In a given column, the values should mean the same thing across all rows, as well as be the same type. For example, a column representing wind speed should contain only numbers and should be in the same unit for all cells in the column. In other words, the point is for all of the values in a given column to be directly comparable.

1. Choose the most appropriate data type for the column. To do this, think about how the variable will be used in an analysis (e.g. something may often be written out as a fraction, but the most appropriate predictor is numeric)
   - Convert values to the best type if necessary
   - Tip: if an identifier is all numbers, it should still be a character string (which also prevents it from being converted to scientifc notation)
2. Ensure all values are that same type (e.g. if it's integer, all values should be only integers, no labels with units etc. in any cells)
   - 🚨Excel caution: if you choose to use Excel for data entry/manipulation, be aware of how it notoriously changes or encodes variable types (e.g. the infamous date/time problems)
3. Beware of leading/trailing/extra white spaces. These can hide, and cause a change in variable type when read in or cause 2 values to differ unintentionally (e.g. in R, this could accidentally turn into "apple" and "apple " read as 2 separate values)
4. If a value is NA, leave the cell blank (rather than typing "NA" etc.)

### Type specific considerations
- Numeric values: be careful to make sure it is the same quantity on the same scale in every cell in the column (is the column a total number, a number per x, a ratio, etc.?)
- If it's a character string that will be a categorical variable (i.e. groups or effects in an analysis)...
    - Define your categories of interest and apply them such that only the exact values for each category are in the column (for example, if your categories are A, B and C, ONLY use those values and clean the data so that there are no variations, e.g. no "A" "cat A" etc.)
    - Keep letter case identical for each category. Systems like R and others consider different case letters to be different characters
    - Avoid punctuation besides _ and : (the latter should be used for time only)


## Data Cleaning
Once you have entered the data, look for errors. My recommended way to do this is to read it into your analytical software of choice, where it can be easier to spot an unintentional data type variation. I do all of my data checking in R, reading in the dataset and doing the following operations.

1. Check the variable type of each column, and see if it's what you expect (e.g. if a column that is of type double is read in as a character, that's a clue that a letter or whitespace is hiding in a given cell)
2. To find unexpected values...
    - look at the unique values in each column, if there aren't many. This is an easy way to find...
        - the wrong type of value entered into a column
        - incorrect whitespaces
        - typos
        - categories that should be lumped
   - sort the column to see high and low values, to see if something unexpected ends up at the top or bottom
3. For numeric columns, look at min and max values. Do they make sense?
4. If you have an identifier to match across datasets, are all the values for that identifier in each set? Should they be? Investigate to see if there are missing records that should be there
5. If you're working in R and casting variable types, you might get this warning "NAs introduced by coercion." It means there were values it could not be converted into the type, so find those new NAs and figure out what values could not be converted/why
6. Make sure there aren't duplicated values in columns where there shouldn't be
7. Spatial data: plot or understand the bounds (e.g. lat/lon) of your data, and look for erroneous values outside the expected bounds