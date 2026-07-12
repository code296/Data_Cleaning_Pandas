# Data_Cleaning_Pandas
# Customer Call List — Data Cleaning

Cleaning a messy `Customer Call List.xlsx` dataset using Python (Pandas) in VS Code. The goal is to fix inconsistent formatting, remove junk columns, standardize values, and drop unusable/unwanted rows.

## Setup

```python
import pandas as pd

df = pd.read_excel("Customer Call List.xlsx")
df
```

## Steps

### 1. Remove Duplicate Rows
```python
df = df.drop_duplicates()
```

### 2. Drop Unnecessary Columns
```python
df = df.drop(columns="Not_Useful_Column")
```

### 3. Strip Junk Characters from `Last_Name`
Removes stray characters like `...`, `/`, `_` from the edges of names.

```python
df["Last_Name"] = df["Last_Name"].str.strip("123./_")
df["Last_Name"] = df["Last_Name"].str.replace("NaN", '')
```

`str.strip()` only removes the given characters from the **start and end** of the string, not the middle — useful when junk characters were tacked on during data entry.

### 4. Clean `Phone_Number` Formatting
Remove everything except digits, then reformat as `XXX-XXX-XXXX`:

```python
df["Phone_Number"] = df["Phone_Number"].str.replace('[^a-zA-Z0-9]', '', regex=True)

df["Phone_Number"] = df["Phone_Number"].apply(lambda x: x[0:3] + '-' + x[3:6] + '-' + x[6:10])
```

**Note:** `regex=True` is required — otherwise pandas treats the pattern as a literal string and nothing gets replaced.

Leftover artifacts from formatting missing numbers (`"nan--"`, `"Na--"`) get cleaned up separately:

```python
df["Phone_Number"] = df["Phone_Number"].str.replace("nan--", '')
df["Phone_Number"] = df["Phone_Number"].str.replace("Na--", '')
```

### 5. Clean Up `nan` Text in `Last_Name`
When missing values get converted to strings, they show up as the literal text `"nan"` — this removes that:

```python
df["Last_Name"] = df["Last_Name"].apply(lambda x: str(x))
df["Last_Name"] = df["Last_Name"].str.replace("nan", '')
```

### 6. Split `Address` into Separate Columns
```python
df[["Street_Address", "State", "Zip_Code"]] = df["Address"].str.split(',', n=2, expand=True)
```

**Note:** In newer pandas, `n` must be passed as a keyword argument (not positional), or it raises a `TypeError`.

### 7. Standardize Yes/No Columns
Shorten `Yes`/`No` to `Y`/`N` for consistency:

```python
df["Paying Customer"] = df["Paying Customer"].str.replace("No", 'N')
df["Paying Customer"] = df["Paying Customer"].str.replace("Yes", 'Y')

df["Do_Not_Contact"] = df["Do_Not_Contact"].str.replace("Yes", 'Y')
df["Do_Not_Contact"] = df["Do_Not_Contact"].str.replace("No", 'N')
```

### 8. Fill Missing Values
Replace all remaining `NaN` values with an empty string:

```python
df = df.fillna('')
```

### 9. Drop Rows with No Phone Number
Using a `for` loop to check each row and drop the ones with a blank `Phone_Number`:

```python
for x in df.index:
    if df.loc[x, "Phone_Number"] == '':
        df.drop(x, inplace=True)
```

### 10. Drop Rows Marked "Do Not Contact"
```python
for x in df.index:
    if df.loc[x, "Do_Not_Contact"] == 'Y':
        df.drop(x, inplace=True)
```

**Alternative approach** using `dropna()` instead of a loop:
```python
# df = df.dropna(subset="Phone_Number")
```

### 11. Reset the Index
After dropping rows, the index has gaps — reset it so it's continuous again:

```python
df = df.reset_index(drop=True)
```

## Key Takeaways
- Always pass `regex=True` when using regex patterns in `str.replace()` — otherwise it silently does nothing.
- `n` in `str.split()` must be a keyword argument in newer pandas versions.
- Converting a column with `.apply(lambda x: str(x))` before doing text cleanup can turn missing values into the literal string `"nan"`, which then needs its own cleanup step.
- Reset the index after dropping rows to avoid gaps.
- Dropping rows inside a `for` loop with `df.drop(x, inplace=True)` works, but `df.dropna(subset=...)` or boolean filtering (`df = df[df["col"] != value]`) is usually cleaner and faster.
