╔══════════════════════════════════════════════════════════════════╗
║              PANDAS TUTORIAL — NBA PLAYER STATS EDITION          ║
║                  A Beginner's Guide to Data Analysis             ║
╚══════════════════════════════════════════════════════════════════╝

FILES INCLUDED
──────────────
  nba_players.csv         → The dataset (30 NBA players, 2023 season stats)
  nba_pandas_tutorial.py  → Python tutorial script with all examples
  readme.txt              → This guide


PREREQUISITES
─────────────
  Python 3.x installed
  Install pandas:  pip install pandas
  Install openpyxl (for Excel export): pip install openpyxl


THE DATASET — nba_players.csv
──────────────────────────────
  Columns:
    ID          → Unique player ID
    Name        → Player full name
    Team        → NBA team name
    Position    → PG (Point Guard), SG (Shooting Guard), SF (Small
                  Forward), PF (Power Forward), C (Center)
    Points      → Points per game (PPG)
    Rebounds    → Rebounds per game (RPG)
    Assists     → Assists per game (APG)
    Steals      → Steals per game
    Blocks      → Blocks per game
    Turnovers   → Turnovers per game
    Season      → Season year
    AllStar     → True/False — was this player an All-Star?


STEP-BY-STEP PANDAS CONCEPTS
══════════════════════════════

┌─────────────────────────────────────────────────────────────────┐
│ STEP 1 — IMPORTING PANDAS                                        │
└─────────────────────────────────────────────────────────────────┘
  import pandas as pd

  pandas is the core library for data manipulation.
  "pd" is the standard alias everyone uses.


┌─────────────────────────────────────────────────────────────────┐
│ STEP 2 — LOADING DATA                                            │
└─────────────────────────────────────────────────────────────────┘
  df = pd.read_csv('nba_players.csv')

  • "df" stands for DataFrame — think of it as a table/spreadsheet.
  • For tab-separated files: pd.read_csv('file.txt', delimiter='\t')
  • For Excel files:         pd.read_excel('file.xlsx')


┌─────────────────────────────────────────────────────────────────┐
│ STEP 3 — PEEKING AT YOUR DATA                                    │
└─────────────────────────────────────────────────────────────────┘
  df.head(5)      → Shows the first 5 rows
  df.tail(3)      → Shows the last 3 rows
  df.columns      → Lists all column names (NOT callable — no "()")
  df.shape        → Returns (number of rows, number of columns)
  df.describe()   → Summary stats: mean, std deviation, min, max
  df.dtypes       → Shows data type of each column


┌─────────────────────────────────────────────────────────────────┐
│ STEP 4 — READING SPECIFIC COLUMNS AND ROWS                       │
└─────────────────────────────────────────────────────────────────┘
  df['Name']                    → Single column (returns a Series)
  df[['Name','Points']]         → Multiple columns (returns a DataFrame)
  df['Name'][0:5]               → First 5 values of the Name column

  df.iloc[0]                    → First row by position
  df.iloc[1:4]                  → Rows 1, 2, 3 by position
  df.iloc[2, 1]                 → Row 2, Column 1 (specific cell)

  NOTE:
    .iloc  → uses INTEGER position (0, 1, 2...)
    .loc   → uses LABEL/CONDITION (see filtering below)


┌─────────────────────────────────────────────────────────────────┐
│ STEP 5 — ITERATING THROUGH ROWS                                  │
└─────────────────────────────────────────────────────────────────┘
  for index, row in df.iterrows():
      print(index, row['Name'], row['Points'])

  • "index" is the row number
  • "row" is a Series — access columns by name with row['ColumnName']
  • If you don't specify a column, every column is printed


┌─────────────────────────────────────────────────────────────────┐
│ STEP 6 — FILTERING DATA (loc)                                    │
└─────────────────────────────────────────────────────────────────┘
  df.loc[df['Position'] == 'PG']              → Only Point Guards
  df.loc[df['Points'] > 28]                   → Scorers above 28 PPG
  df.loc[df['AllStar'] == True]               → All-Star players only

  MULTIPLE CONDITIONS:
    & = AND    | = OR    ~ = NOT

  df.loc[(df['Position'] == 'C') & (df['Points'] > 22)]
  → Centers who score more than 22 PPG

  IMPORTANT: Each condition must be wrapped in parentheses ( )


┌─────────────────────────────────────────────────────────────────┐
│ STEP 7 — SORTING                                                 │
└─────────────────────────────────────────────────────────────────┘
  df.sort_values('Points', ascending=False)   → Highest scorers first
  df.sort_values('Name', ascending=True)      → Alphabetical A→Z

  MULTI-COLUMN SORT:
  df.sort_values(['Position','Points'], ascending=[True, False])
  → Position A→Z, then Points highest→lowest within each position


┌─────────────────────────────────────────────────────────────────┐
│ STEP 8 — CREATING NEW COLUMNS                                    │
└─────────────────────────────────────────────────────────────────┘
  Simple math:
    df['Total'] = df['Points'] + df['Rebounds'] + df['Assists']

  Sum a range of columns:
    df['ImpactScore'] = df.iloc[:, 4:9].sum(axis=1)

    • ":"       → all rows
    • "4:9"     → columns at positions 4 through 8
    • axis=1    → sum across columns (horizontal)
    • axis=0    → sum across rows (vertical)

  Drop a column:
    df = df.drop(columns=['ImpactScore'])

  Reorder columns:
    cols = list(df.columns.values)
    df = df[cols[0:2] + [cols[-1]] + cols[2:-1]]

    • cols[-1]   → the last column
    • [cols[-1]] → wrap in a list so it can be concatenated


┌─────────────────────────────────────────────────────────────────┐
│ STEP 9 — STRING FILTERING (contains / regex)                     │
└─────────────────────────────────────────────────────────────────┘
  df.loc[df['Team'].str.contains('Warriors')]
  → Rows where Team includes "Warriors"

  df.loc[~df['Team'].str.contains('Lakers')]
  → Rows where Team does NOT include "Lakers" (~ = NOT)

  df.loc[df['Position'].str.contains('PG|SG', regex=True)]
  → Rows where Position is PG OR SG (| = OR in regex)

  CASE-INSENSITIVE (flags=re.I):
    import re
    df.loc[df['Name'].str.contains('^j', flags=re.I, regex=True)]
  → Names that start with J or j

  REGEX QUICK REFERENCE:
    ^        → starts with
    [a-z]*   → any lowercase letters (zero or more)
    |        → OR
    re.I     → ignore case


┌─────────────────────────────────────────────────────────────────┐
│ STEP 10 — CHANGING VALUES                                        │
└─────────────────────────────────────────────────────────────────┘
  Change a value based on condition:
    df.loc[df['Position'] == 'SF', 'Position'] = 'SmallForward'

  Change multiple columns at once:
    df.loc[df['Points'] > 30, ['AllStar']] = [True]


┌─────────────────────────────────────────────────────────────────┐
│ STEP 11 — GROUPBY & AGGREGATION                                  │
└─────────────────────────────────────────────────────────────────┘
  Average stats per position:
    df.groupby(['Position']).mean(numeric_only=True)

  Sort after grouping:
    df.groupby(['Position']).mean(numeric_only=True) \
      .sort_values('Points', ascending=False)

  Aggregate different stats per group:
    df.groupby(['Team']).agg({
        'Points':   'mean',
        'Rebounds': 'mean',
        'AllStar':  'sum'
    })

  Count players per team:
    df['count'] = 1
    df.groupby(['Team']).count()['count']


┌─────────────────────────────────────────────────────────────────┐
│ STEP 12 — CHUNKED PROCESSING (for large files)                   │
└─────────────────────────────────────────────────────────────────┘
  When your CSV is too large to load all at once:

    new_df = pd.DataFrame(columns=df.columns)

    for chunk in pd.read_csv("nba_players.csv", chunksize=10):
        results = chunk.groupby(['Position']).mean(numeric_only=True)
        new_df = pd.concat([new_df, results])

  • chunksize=10 → reads 10 rows at a time
  • pd.concat()  → stacks DataFrames vertically (like appending rows)


┌─────────────────────────────────────────────────────────────────┐
│ STEP 13 — SAVING YOUR DATA                                       │
└─────────────────────────────────────────────────────────────────┘
  CSV file:
    df.to_csv("nba_modified.csv", index=False)
    • index=False → don't write row numbers to the file

  Excel file:
    df.to_excel("nba_modified.xlsx", index=False)
    (requires: pip install openpyxl)

  Tab-separated text:
    df.to_csv("nba_modified.txt", index=False, sep='\t')


COMMON MISTAKES TO AVOID
─────────────────────────
  ✗  df.columns()          → WRONG — .columns is not a function
  ✓  df.columns            → CORRECT

  ✗  df.loc[0]             → WRONG for position-based access
  ✓  df.iloc[0]            → CORRECT for position-based access

  ✗  df[df['Points']>28 & df['AllStar']==True]
  ✓  df[(df['Points']>28) & (df['AllStar']==True)]
     Each condition needs its own parentheses!

  ✗  df.sort_values('Points') → modifies nothing (returns new df)
  ✓  df = df.sort_values('Points') OR df.sort_values(..., inplace=True)


QUICK REFERENCE CHEATSHEET
────────────────────────────
  Load            pd.read_csv('file.csv')
  Peek            df.head() / df.tail() / df.describe()
  Single column   df['ColumnName']
  Multi column    df[['Col1','Col2']]
  Filter row      df.loc[df['Col'] == value]
  Row by index    df.iloc[n]
  Sort            df.sort_values('Col', ascending=False)
  New column      df['New'] = df['A'] + df['B']
  Drop column     df.drop(columns=['Col'])
  Group & avg     df.groupby(['Col']).mean()
  Save CSV        df.to_csv('out.csv', index=False)


Happy data wrangling! 🏀
