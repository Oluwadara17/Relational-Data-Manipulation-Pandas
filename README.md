## Project Overview
In real-world data science, information is rarely stored in a single flat file. This project addresses the challenge of combining and cleaning data from multiple sources. Using a relational dataset (based on the Harry Potter universe), this repository showcases how to handle complex data architectures through programmatic joins, handling missing values, and restructuring data for analysis.

## Key Learning Objectives
Relational Merging: Mastering inner, outer, left, and right joins to connect tables.

Data Concatenation: Using pd.concat to unify datasets with similar schemas (e.g., combining separate house tables).

Logical Overwrites: Implementing combine_first to patch missing data in primary records using secondary sources.

Data Integrity: Identifying and resolving discrepancies between related tables using key identifiers.

## Repository Structure
The project utilizes an Excel workbook containing several relational sheets, which are processed individually:

House Tables: gryffindor.csv, slytherin.csv, hufflepuff.csv, ravenclaw.csv.

Attribute Tables: Specialized data regarding wand details, color (eyes/hair), and loyalty affiliations.

Relational Keys: Consistent ID mapping across all tables to facilitate precise merging.

## Technical Stack
Python 3.x

Pandas: The core library for data manipulation and relational operations.

Jupyter Notebook: For interactive, documented data wrangling workflows.

OpenPyXL: To handle Excel-based relational data sources.

## Methodology
Data Extraction: Loading multiple sheets from harry_potter.xlsx into individual Pandas DataFrames.

Structural Unification: Using pd.concat to merge the four separate house DataFrames into a single master character list.

Attribute Enrichment: Iteratively joining the master list with supplemental tables (Wand, Color, Loyalty) to build a high-dimensional dataset.

Handling Sparsity: Using combine_first to ensure that "Death" dates and "Blood Status" are accurately filled from specialized tables without losing existing information.

Validation: Performing value counts and distribution analysis (e.g., Species, Blood Status, and Gender) to ensure data consistency post-merge.

## How to Use
Clone the repo:

Bash
git clone https://github.com/YourUsername/Relational-Data-Manipulation-Pandas.git
Install dependencies:

Bash
pip install pandas openpyxl
Run the Notebook:
Open Harry Potter_Student Template.ipynb in Jupyter or Google Colab and follow the step-by-step wrangling process.
