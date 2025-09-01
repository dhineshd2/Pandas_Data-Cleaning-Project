import pandas as pd

# Load data
df = pd.read_excel("world_sales_data_cleaning_project.xlsx")

# View the first few records
print(df.head())

# Check overall structure
print(df.info())

# Summary statistics
print(df.describe())

# Check for missing values
print(df.isnull().sum())

# Check for duplicate rows
print(df.duplicated().sum())


# Remove duplicates
df.drop_duplicates(inplace=True)

# Fill missing values
df['Customer_Age'].fillna(df['Customer_Age'].median(), inplace=True)
df['Review_Rating'].fillna(df['Review_Rating'].mode()[0], inplace=True)

# Standardize text
df.columns = df.columns.str.strip()
df['Country'] = df['Country'].str.title()
df['Payment_Method'] = df['Payment_Method'].str.title()
df['Customer_Name'] = df['Customer_Name'].str.title()

# Validate Total_Sale
df['Total_Sale'] = df['Price'] * df['Quantity']

# Format date
df['Sale_Date'] = pd.to_datetime(df['Sale_Date'])

# Save cleaned data
df.to_csv("cleaned_world_sales_data.csv", index=False)
