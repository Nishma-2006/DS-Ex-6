# DS-Ex-6
# EXNO-6-DS-DATA VISUALIZATION USING SEABORN LIBRARY

# Aim:
  To Perform Data Visualization using seaborn python library for the given datas.

# EXPLANATION:
Data visualization is the graphical representation of information and data. By using visual elements like charts, graphs, and maps, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.

# Algorithm:
STEP 1:Include the necessary Library.

STEP 2:Read the given Data.

STEP 3:Apply data visualization techniques to identify the patterns of the data.

STEP 4:Apply the various data visualization tools wherever necessary.

STEP 5:Include Necessary parameters in each functions.

# Program:
```

 # Step 1: Include the necessary libraries

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set(style="whitegrid")

# Step 2: Read the dataset

df = sns.load_dataset("titanic")
print(df.head())

# Step 3: Visualize missing values

plt.figure(figsize=(8, 5))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()
# Step 4: Countplot - Passenger Gender

plt.figure(figsize=(8, 5))
sns.countplot(data=df, x='sex', palette='pastel')
plt.title("Passenger Count by Gender")
plt.xlabel("Gender")
plt.ylabel("Count")
plt.show()

# Countplot - Passenger Class and Survival

plt.figure(figsize=(8, 5))
sns.countplot(data=df, x='survived', hue='class', palette='Set2')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.show()

# Step 5: Histogram - Age Distribution

plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', bins=30, kde=True, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 6: Boxplot - Age across Passenger Classes

plt.figure(figsize=(8, 5))
sns.boxplot(data=df, x='pclass', y='age', palette='muted')
plt.title("Age Distribution across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 7: Pairplot - Relationship between Features

sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 8: Correlation Heatmap

plt.figure(figsize=(10, 7))

corr_matrix = df.select_dtypes(include='number').corr()

sns.heatmap(
    corr_matrix,
    annot=True,
    cmap='Blues',
    linewidths=0.5
)

plt.title("Correlation Matrix Heatmap")
plt.show()
````

### OUTPUT:


<img width="908" height="942" alt="image" src="https://github.com/user-attachments/assets/ad9c392f-da98-4910-a3b6-43ece017474e" />

<img width="1705" height="698" alt="image" src="https://github.com/user-attachments/assets/083f127c-8616-4d73-b549-70186cab17f1" />

<img width="1175" height="595" alt="image" src="https://github.com/user-attachments/assets/db283792-8ae7-457d-b57e-da8dcc72729a" />

<img width="1732" height="706" alt="image" src="https://github.com/user-attachments/assets/b066cb1e-a548-4090-be37-2a57fe67603e" />

<img width="1151" height="587" alt="image" src="https://github.com/user-attachments/assets/4aee9090-dd19-43a9-9647-7aaaa7c26f69" />

<img width="1372" height="972" alt="image" src="https://github.com/user-attachments/assets/787d2adf-92e2-40af-98fc-82b041e0b560" />


<img width="1265" height="791" alt="image" src="https://github.com/user-attachments/assets/f06f6af3-48da-4165-8c04-c4623924ffda" />



# Result:
 The -DATA VISUALIZATION USING SEABORN LIBRARY executed successfully.
