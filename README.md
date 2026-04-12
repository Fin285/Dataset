import pandas as pd

data = pd.read_csv(r"C:\Users\finle\Documents\archive\covid_19_clean_complete.csv")
data.columns = data.columns.str.strip()
data['Date'] = pd.to_datetime(data['Date'])

month_input = input("Enter a month (1-12 or month name e.g. January): ")

try:
    if month_input.isdigit():
        month = int(month_input)
    else:
        month = pd.to_datetime(month_input, format='%B').month
except:
    print("Invalid month input")
    exit()

filtered = data[data['Date'].dt.month == month]

deaths_by_country = filtered.groupby('Country/Region')['Deaths'].sum()

max_country = deaths_by_country.idxmax()
max_deaths = deaths_by_country.max()

print(f"Country with most deaths in month {month}: {max_country} ({max_deaths} deaths)")
