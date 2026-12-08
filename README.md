**EXP 3 - Delhi Air Quality Analysis**

**Aim**


To compare air quality parameters in Delhi across different stations and analyze the relationship between pollutants (e.g., PM2.5 and NO₂) using scatter plots and correlation analysis.


**Procedure / Algorithm**

1)Load the dataset using pandas.

2)Preprocess the data:

3)Convert the date column (period.datetimeFrom.utc) to datetime format.

4)Drop missing or invalid values.

5)Pivot the dataset so each pollutant (parameter) becomes a separate column.

6)Plot scatter plot between PM2.5 and NO₂ to study their relationship.

7)Plot correlation heatmap between all pollutants to identify relationships.

8)Interpret the results — identify which pollutants are correlated and which stations are most polluted.


**Program**

**Name : S RITHIKA**

**Reg No: 212225040344**

#Write your code here
1.
```

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.preprocessing import MinMaxScaler, StandardScaler

# Load dataset
df = pd.read_csv("del-sirifort-cpcb-2024-25 (1).csv")

# Display dataset
print("Dataset Shape:", df.shape)
print("\nFirst 5 Rows:")
display(df.head())

```
2
```

# Select required columns
cols = [
    'PM2.5 (µg/m³)',
    'PM10 (µg/m³)',
    'NO2 (µg/m³)',
    'Ozone (µg/m³)'
]

data = df[cols].copy()

# Convert columns into numeric format
for col in cols:
    data[col] = pd.to_numeric(data[col], errors='coerce')

# Check missing values before handling
print("Missing Values Before:")
print(data.isnull().sum())

# Replace missing values with median
data = data.fillna(data.median())

# Check missing values after handling
print("\nMissing Values After:")
print(data.isnull().sum())

print("\nCleaned Dataset:")
display(data.head())
```

3
```

plt.figure(figsize=(12, 8))

for i, col in enumerate(cols):
    plt.subplot(2, 2, i+1)
    plt.hist(data[col], bins=30, edgecolor='black')
    plt.title(col)
    plt.xlabel("Concentration")
    plt.ylabel("Frequency")

plt.tight_layout()
plt.show()

```
4
```

spread = pd.DataFrame(index=cols)

spread['Range'] = data.max() - data.min()
spread['Variance'] = data.var()
spread['Standard Deviation'] = data.std()
spread['Coefficient of Variation (%)'] = (
    data.std() / data.mean()
) * 100

print("Measures of Spread:")
display(spread)


```

5

```

plt.figure(figsize=(12, 7))

for i, col in enumerate(cols):
    plt.subplot(2, 2, i+1)
    sns.boxplot(y=data[col])
    plt.title(col)

plt.tight_layout()
plt.show()

# Detect outliers using IQR
print("Outlier Detection:")

for col in cols:
    Q1 = data[col].quantile(0.25)
    Q3 = data[col].quantile(0.75)

    IQR = Q3 - Q1

    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR

    outliers = data[
        (data[col] < lower) | (data[col] > upper)
    ]

    print("\n", col)
    print("Lower Bound:", lower)
    print("Upper Bound:", upper)
    print("Number of Outliers:", len(outliers))


```
6
```

minmax = MinMaxScaler()

minmax_values = minmax.fit_transform(data)

minmax_df = pd.DataFrame(
    minmax_values,
    columns=cols
)

print("Min-Max Scaled Values:")
display(minmax_df.head(10))

# Save all scaled values
minmax_df.to_csv("MinMax_Scaled_Data.csv", index=False)


```

7
```

scaler = StandardScaler()

standard_values = scaler.fit_transform(data)

standard_df = pd.DataFrame(
    standard_values,
    columns=cols
)

print("Z-Score Standardized Values:")
display(standard_df.head(10))

# Save all standardized values
standard_df.to_csv("Standardized_Data.csv", index=False)
```
8
```


def gini_coefficient(values):
    values = np.array(values, dtype=float)

    values = values[np.isfinite(values)]
    values = np.sort(values)

    n = len(values)

    if n == 0 or np.sum(values) == 0:
        return np.nan

    index = np.arange(1, n + 1)

    gini = (
        2 * np.sum(index * values) /
        (n * np.sum(values))
    ) - ((n + 1) / n)

    return gini


print("Gini Coefficient:")

for col in cols:
    gini = gini_coefficient(data[col])
    print(col, ":", round(gini, 4))

```
9
```


# Create Numerical Summary
summary = pd.DataFrame(index=cols)

summary['Mean'] = data.mean()
summary['Median'] = data.median()
summary['Mode'] = data.mode().iloc[0]
summary['Minimum'] = data.min()
summary['Q1'] = data.quantile(0.25)
summary['Q3'] = data.quantile(0.75)
summary['Maximum'] = data.max()


# Create Measures of Spread
spread = pd.DataFrame(index=cols)

spread['Range'] = data.max() - data.min()
spread['Variance'] = data.var()
spread['Standard Deviation'] = data.std()
spread['Coefficient of Variation (%)'] = (
    data.std() / data.mean()
) * 100


# Create Gini Results
def gini_coefficient(values):
    values = np.array(values, dtype=float)
    values = np.sort(values)
    n = len(values)

    if n == 0 or np.sum(values) == 0:
        return np.nan

    index = np.arange(1, n + 1)

    return (2 * np.sum(index * values) /
            (n * np.sum(values))) - ((n + 1) / n)


gini_results = pd.DataFrame({
    'Pollutant': cols,
    'Gini Coefficient': [
        gini_coefficient(data[col]) for col in cols
    ]
})


# Display all results
print("========== NUMERICAL SUMMARY ==========")
display(summary)

print("========== MEASURES OF SPREAD ==========")
display(spread)

print("========== GINI COEFFICIENT ==========")
display(gini_results)


# Save results
summary.to_csv("Numerical_Summary.csv")
spread.to_csv("Measures_of_Spread.csv")
gini_results.to_csv("Gini_Results.csv", index=False)

print("All results saved successfully!")


```

**Output**

<img width="1262" height="841" alt="image" src="https://github.com/user-attachments/assets/c0996d77-5386-4deb-bdae-2e5359edda5a" />
<img width="1017" height="812" alt="image" src="https://github.com/user-attachments/assets/bfba15a5-7b17-4196-8432-3f8d54a7fe12" />
<img width="1002" height="815" alt="image" src="https://github.com/user-attachments/assets/2d837b05-f55a-4039-8801-8d14b4e3ab74" />
<img width="1007" height="403" alt="image" src="https://github.com/user-attachments/assets/51b70bb1-938e-4c19-8734-dfe6f518614c" />

<img width="1033" height="798" alt="image" src="https://github.com/user-attachments/assets/2426cad6-e38a-41ac-babf-464df949af70" />
<img width="1052" height="788" alt="image" src="https://github.com/user-attachments/assets/528bb8a7-79c0-4300-a4a2-b8dfd51ad5f6" />
<img width="1046" height="617" alt="image" src="https://github.com/user-attachments/assets/ecbe4c22-577d-491d-8fb2-0d55aebb8021" />
<img width="1018" height="801" alt="image" src="https://github.com/user-attachments/assets/cacf8c84-d0a3-45f0-b6cb-41b9adf2d248" />

<img width="966" height="747" alt="image" src="https://github.com/user-attachments/assets/26152375-b315-4e9c-8dbc-cf3f74b1567b" />
<img width="982" height="807" alt="image" src="https://github.com/user-attachments/assets/3d83327d-224d-414e-999c-79728deaf52f" />

**Interpretation**

1)PM2.5 and NO₂ show a strong positive correlation, suggesting that both pollutants increase together, likely due to vehicle and industrial emissions.

2)  # write other insights
```
1. Correlation Analysis Between Pollutants
PM2.5 and PM10 show a strong positive correlation. This indicates that both pollutants generally increase together.
2. Monthly Pollution Trend Analysis
January and November show higher average PM2.5 concentrations, while August shows relatively lower concentrations. This indicates seasonal variations in air quality.
3. Hourly Pollution Analysis
Pollutant concentrations change throughout the day. PM2.5 and Ozone show different hourly patterns due to variations in environmental conditions.
4. Missing Value Analysis
PM2.5 has the highest percentage of missing observations compared with PM10, NO₂ and Ozone. Proper handling of missing values is important for accurate analysis.
5. Daily Average Pollution Analysis
Daily average calculations help identify changes in pollutant concentrations and detect days with unusually high pollution levels
```

**Result**

The dataset was successfully loaded and processed to extract pollutant-wise and station-wise air quality data for Delhi.


