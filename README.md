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

# Coding and Output:
 Include the necessary coding and corresponding screenshots

 ```

# Step 1: Import necessary libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# Set visualization style
sns.set(style="whitegrid")
plt.rcParams['figure.figsize'] = (10, 6)

# Step 2: Load Titanic dataset
df = sns.load_dataset("titanic")

print("Dataset Loaded Successfully!\n")
print(df.head())

# Step 3: Visualize missing values using a heatmap
plt.figure(figsize=(10, 6))
sns.heatmap(df.isnull(), cbar=False, cmap='viridis', yticklabels=False)
plt.title("Missing Values Heatmap")
plt.show()

# Step 4: Countplot - Number of passengers by gender
plt.figure(figsize=(8, 5))
sns.countplot(x='sex', data=df, palette='Set2')
plt.title("Count of Passengers by Gender")
plt.xlabel("Sex")
plt.ylabel("Count")
plt.show()

# Step 5: Countplot - Survival status by passenger class
plt.figure(figsize=(8, 5))
sns.countplot(x='survived', hue='pclass', data=df, palette='Set1')
plt.title("Survival Count by Passenger Class")
plt.xlabel("Survived (0 = No, 1 = Yes)")
plt.ylabel("Count")
plt.legend(title='Pclass')
plt.show()

# Step 6: Histogram - Distribution of passenger ages
plt.figure(figsize=(8, 5))
sns.histplot(data=df, x='age', kde=True, bins=30, color='skyblue')
plt.title("Age Distribution of Passengers")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

# Step 7: Boxplot - Age vs Passenger Class
plt.figure(figsize=(8, 5))
sns.boxplot(x='pclass', y='age', data=df, palette='pastel')
plt.title("Age Distribution Across Passenger Classes")
plt.xlabel("Passenger Class")
plt.ylabel("Age")
plt.show()

# Step 8: Pairplot - Relationships among numerical features
sns.pairplot(
    df[['age', 'fare', 'pclass', 'survived']],
    hue='survived',
    palette='coolwarm'
)
plt.suptitle("Pairwise Relationships", y=1.02)
plt.show()

# Step 9: Correlation heatmap
corr = df.select_dtypes(include='number').corr()

plt.figure(figsize=(10, 7))
sns.heatmap(corr, annot=True, cmap='Blues', linewidths=0.5)
plt.title("Correlation Matrix Heatmap")
plt.show()
```


<img width="413" height="188" alt="Screenshot 2026-12-07 221923" src="https://github.com/user-attachments/assets/59d10786-c8a4-46a0-a0b6-7e80885cd04f" />


<img width="528" height="409" alt="Screenshot 2026-12-07 221938" src="https://github.com/user-attachments/assets/58785dd2-197f-4695-b1ab-a93e80a861e9" />


<img width="465" height="318" alt="Screenshot 2026-12-07 221954" src="https://github.com/user-attachments/assets/b2bbb7b0-af1a-441c-a92c-0aa0b07f86fe" />


<img width="465" height="318" alt="Screenshot 2026-12-07 221954" src="https://github.com/user-attachments/assets/d9a885db-1b48-4fdc-9107-4de779680a80" />


<img width="465" height="318" alt="Screenshot 2026-12-07 221954" src="https://github.com/user-attachments/assets/b0e1cd29-5149-4981-a8e0-54ecdc4e3958" />

<img width="456" height="314" alt="Screenshot 2026-12-07 222045" src="https://github.com/user-attachments/assets/67535e1c-0232-40a9-a2a1-eac7f7ae44df" />







# Result:
To successfully verify the Data Visualization using seaborn python library for the given datas.
