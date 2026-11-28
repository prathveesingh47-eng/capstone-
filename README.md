# capstone-
Patient_ID,Age,Gender,Disease,Admission_Date,Discharge_Date,Treatment_Cost,City
P001,25,Male,Fever,2024-01-10,2024-01-15,5000,Delhi
P002,45,Female,Diabetes,2024-02-05,2024-02-12,15000,Mumbai
P003,60,Male,Heart Disease,2024-03-01,2024-03-20,50000,Delhi
P004,30,Female,Fever,2024-04-10,2024-04-14,4000,Chennai
P005,55,Male,Diabetes,2024-05-05,2024-05-11,18000,Bangalore
P006,70,Female,Heart Disease,2024-06-01,2024-06-18,60000,Mumbai
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load dataset
df = pd.read_csv("hospital_data.csv")

print("===== Dataset Preview =====")
print(df.head())

# Check missing values
print("\n===== Missing Values =====")
print(df.isnull().sum())

# Remove duplicates
df = df.drop_duplicates()

# Convert dates
df['Admission_Date'] = pd.to_datetime(df['Admission_Date'])
df['Discharge_Date'] = pd.to_datetime(df['Discharge_Date'])

# Calculate hospital stay
df['Length_of_Stay'] = (
    df['Discharge_Date'] - df['Admission_Date']
).dt.days

# Age Group Creation
def age_group(age):
    if age < 18:
        return 'Child'
    elif age < 60:
        return 'Adult'
    else:
        return 'Senior'

df['Age_Group'] = df['Age'].apply(age_group)

print("\n===== Cleaned Dataset =====")
print(df)

# Basic Statistics
print("\nAverage Treatment Cost:",
      df['Treatment_Cost'].mean())

print("Average Length of Stay:",
      df['Length_of_Stay'].mean())

# Disease Distribution
plt.figure(figsize=(8,5))
sns.countplot(x='Disease', data=df)
plt.title('Disease Distribution')
plt.xticks(rotation=45)
plt.show()

# Gender Distribution
plt.figure(figsize=(6,6))
df['Gender'].value_counts().plot.pie(
    autopct='%1.1f%%'
)
plt.title('Gender Distribution')
plt.ylabel('')
plt.show()

# Treatment Cost by Disease
plt.figure(figsize=(8,5))
sns.barplot(
    x='Disease',
    y='Treatment_Cost',
    data=df
)
plt.title('Treatment Cost by Disease')
plt.xticks(rotation=45)
plt.show()

# Age Distribution
plt.figure(figsize=(8,5))
sns.histplot(df['Age'], bins=10, kde=True)
plt.title('Age Distribution')
plt.show()

# Save cleaned data
df.to_csv(
    "cleaned_hospital_data.csv",
    index=False
)

print(
pip install pandas numpy matplotlib seaborn
Hospital-Patient-Management/
│
├── hospital_data.csv
├── hospital_analysis.py
├── cleaned_hospital_data.csv
├── requirements.txt
└── README.md
pandas
numpy
matplotlib
seaborn
<img width="4032" height="774" alt="image" src="https://github.com/user-attachments/assets/fdcab88c-37c0-409e-8344-03c0d6a418a0" />

    "\nCleaned dataset saved as "
    "'cleaned_hospital_data.csv'"
)
