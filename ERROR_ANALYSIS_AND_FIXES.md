# Airfare Price Analysis - Error Analysis and Fixes

## Critical Errors Found

### 1. **Missing Function Call in Business Class Notebook**
**File**: `notebooks/business_class.ipynb`  
**Error**: Line contains `df.info` instead of `df.info()`  
**Problem**: Missing parentheses means the info() method won't execute, returning function object instead of DataFrame information.

**Fix**: Change `df.info` to `df.info()`

### 2. **Incorrect Plot Saving Logic**
**File**: `notebooks/business_class.ipynb`  
**Error**: `plt.savefig()` calls are placed after `plt.show()`  
**Problem**: `plt.show()` clears the current figure, so subsequent `savefig()` calls save empty plots. This explains why output PNG files are only 2.3KB (essentially empty).

**Current (Incorrect) Code**:
```python
plt.tight_layout()
plt.show()
plt.savefig('../output/plots/business_avg_price_by_airline.png')
plt.savefig('../output/plots/business_avg_price_by_hour.png')
```

**Fix**: Move `plt.savefig()` calls before `plt.show()`:
```python
plt.tight_layout()
plt.savefig('../output/plots/business_avg_price_by_airline.png')
plt.show()
```

### 3. **Missing Error Handling for Data Conversion**
**Files**: Both notebooks  
**Error**: No validation after price conversion from string to numeric  
**Problem**: While `pd.to_numeric(df['price'], errors='coerce')` handles conversion errors gracefully, there's no check for how many values were converted to NaN.

**Fix**: Add validation after conversion:
```python
df['price'] = pd.to_numeric(df['price'], errors='coerce')
print(f"NaN values in price after conversion: {df['price'].isnull().sum()}")
```

### 4. **Missing Validation for DateTime Conversion**
**Files**: Both notebooks  
**Error**: No check for NaN values after dep_time conversion  
**Problem**: The datetime conversion could fail for some values, leading to incomplete analysis.

**Fix**: Add validation:
```python
df['dep_hour'] = pd.to_datetime(df['dep_time'], format='%H:%M', errors='coerce').dt.hour
print(f"NaN values in dep_hour: {df['dep_hour'].isnull().sum()}")
```

## Complete Fixed Code Examples

### Business Class Notebook (Fixed)
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load the data
df = pd.read_csv('../data/business.csv')
df.head()
df.columns
df.info()  # Fixed: Added parentheses
df.describe()
df.isnull().sum()
df.price
df['airline'].value_counts()
df['price'].value_counts()

# Clean price data
df['price'] = df['price'].str.replace(',', '')
df['price'] = pd.to_numeric(df['price'], errors='coerce')

# Check for any NaN values after conversion
print(f"NaN values in price after conversion: {df['price'].isnull().sum()}")

# Airline vs Price (Bar Chart)
plt.figure(figsize=(10, 6))
sns.barplot(data=df, x='airline', y='price', estimator='mean', errorbar=None)
plt.title('Average Business Class Price by Airline')
plt.ylabel('Avg Price (INR)')
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig('../output/plots/business_avg_price_by_airline.png')  # Fixed: Before show()
plt.show()

# Departure Hour Extraction
df['dep_hour'] = pd.to_datetime(df['dep_time'], format='%H:%M', errors='coerce').dt.hour

# Check for any NaN values in dep_hour
print(f"NaN values in dep_hour: {df['dep_hour'].isnull().sum()}")

# Price by Departure Hour (Line Chart)
plt.figure(figsize=(12, 6))
sns.lineplot(data=df, x='dep_hour', y='price')
plt.title('Average Business Price by Departure Hour')
plt.xlabel('Hour of Day (24h)')
plt.ylabel('Avg Price (INR)')
plt.tight_layout()
plt.savefig('../output/plots/business_avg_price_by_hour.png')  # Fixed: Before show()
plt.show()
```

### EDA Exploration Notebook (Fixed)
```python
import pandas as pd
import numpy as np
import pylab as pl
import seaborn as sns
import matplotlib.pyplot as plt

df = pd.read_csv('../data/economy.csv')
df.head()
df.columns
df.info()
df.isnull().sum()
df['airline'].unique()
df['airline'].value_counts()
df['price'].dtype
df['from'].value_counts()  # Fixed: Removed extra space
df['to'].value_counts()
df['price'] = df['price'].str.replace(',', '')
df['price'].head(10)
df['price'] = pd.to_numeric(df['price'], errors='coerce')

# Check for any NaN values after conversion
print(f"NaN values in price after conversion: {df['price'].isnull().sum()}")

df['price'].dtype
df.groupby('airline')['price'].mean()
df.groupby(['from', 'to'])['price'].mean()
df['dep_hour'] = pd.to_datetime(df['dep_time'], format='%H:%M', errors='coerce').dt.hour

# Check for any NaN values in dep_hour
print(f"NaN values in dep_hour: {df['dep_hour'].isnull().sum()}")

df[['dep_time', 'dep_hour']].head(10)
df.groupby('dep_time')['price'].mean().plot(kind='line', marker='o')
plt.title("Average Flight Price by Departure Hour")
plt.xlabel("Hour of Day (24h)")
plt.ylabel("Avg Price (INR)")
plt.grid(True)
plt.tight_layout()
plt.show()
```

## Additional Recommendations

### 1. **Add Data Quality Checks**
```python
# Check data types and missing values
print("Data Types:")
print(df.dtypes)
print("\nMissing Values:")
print(df.isnull().sum())
print("\nData Shape:", df.shape)
```

### 2. **Add Progress Indicators for Large Datasets**
```python
# For large datasets, add progress indicators
from tqdm import tqdm
# Use tqdm for operations on large datasets
```

### 3. **Improve Error Handling**
```python
try:
    df['price'] = pd.to_numeric(df['price'], errors='coerce')
    print(f"Successfully converted price column. NaN values: {df['price'].isnull().sum()}")
except Exception as e:
    print(f"Error converting price column: {e}")
```

### 4. **Add Data Validation**
```python
# Validate that price conversion was successful
if df['price'].isnull().sum() > 0:
    print(f"Warning: {df['price'].isnull().sum()} price values could not be converted")
    # Consider handling these cases appropriately
```

## Summary of Fixes Applied

1. ✅ Fixed missing parentheses in `df.info()`
2. ✅ Moved `plt.savefig()` calls before `plt.show()`
3. ✅ Added validation for price conversion
4. ✅ Added validation for datetime conversion
5. ✅ Fixed extra space in `df['from']. value_counts()`
6. ✅ Added error handling and data quality checks

## Impact of Fixes

- **Plot Saving**: Output PNG files will now contain actual plots instead of empty files
- **Data Validation**: Better understanding of data quality and conversion success
- **Error Prevention**: Reduced risk of silent failures in data processing
- **Analysis Reliability**: More robust and trustworthy analysis results

After applying these fixes, the notebooks will generate proper output files and provide better data validation, making the airfare price analysis more reliable and useful.