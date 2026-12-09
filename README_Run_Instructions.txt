Combined Data Cleaning Notebook — Columns 1 to 13

Files included:
- Combined_Data_Cleaning_Columns_1_to_13.ipynb
- supermarket_nutrition_raw.csv (required input file)
- supermarket_cleaned_cols_8_13.csv
- supermarket_cleaned_cols_1_7.csv
- supermarket_cleaned_all_columns.csv

How to run:
1. Extract all files into the same folder.
2. Open Combined_Data_Cleaning_Columns_1_to_13.ipynb in VS Code with the Jupyter extension, or in Jupyter Notebook.
3. Select a Python kernel and choose Run All.
4. Keep supermarket_nutrition_raw.csv in the same folder. The notebook reads this exact filename.

Important:
- The first 48 notebook cells are the original Columns 1-7 work and were preserved without changing their source code.
- The appended section handles Columns 8-13 (missingness type, data types, range/consistency checks, IQR outliers, before/after comparison, linking/saving).
- Columns 8-13 revision: random-vs-structural missingness check; Salt values above 100 set to missing (same rule as the other five columns); gaps inside documented products filled with the Main_Category median (same rule as Part 1, undone if a filled value contradicts another value; Fiber and products with no nutrition panel stay NaN); IQR outliers measured after validity checks; concrete before/after examples added.
- The original source URL, collection method/date, and complete nutrition units were not included in the supplied files. The notebook marks these as team documentation items instead of inventing them.
