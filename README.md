import pandas as pd

data = pd.read_csv(r"/Users/syroppers/Documents/archive/covid_19_clean_complete.csv")
data.columns = data.columns.str.strip()
data['Date'] = pd.to_datetime(data['Date'])

def getDeathsPerMonth(month):
    filtered = data[data['Date'].dt.month == month]
    deaths_by_country = filtered.groupby('Country/Region')['Deaths'].sum()
    max_country = deaths_by_country.idxmax()
    max_deaths = deaths_by_country.max()
    return max_country, max_deaths

def getHighestRatio():
    overall = data.groupby('Country/Region')[['Confirmed', 'Deaths']].sum()
    overall['Ratio'] = overall['Deaths'] / overall['Confirmed'].replace(0, 1)
    max_country = overall['Ratio'].idxmax()
    max_ratio = overall['Ratio'].max()
    return max_country, max_ratio

def getHighestDay():
    confirmed_by_date = data.groupby('Date')['Confirmed'].sum()
    max_date = confirmed_by_date.idxmax()
    max_cases = confirmed_by_date.max()
    return max_date, max_cases

while True:
    print("\nMenu:")
    print("1. Find country with most deaths in a specific month")
    print("2. Find country with highest deaths to confirmed cases ratio overall")
    print("3. Find the day with the most confirmed cases")
    print("4. Exit")
    
    choice = input("Enter your choice (1-4): ").strip()
    
    if choice == '1':
        month_input = input("Enter a month (1-12 or month name e.g. January): ").strip()
        try:
            if month_input.isdigit():
                month = int(month_input)
            else:
                month = pd.to_datetime(month_input, format='%B').month
            max_country, max_deaths = get_most_deaths_in_month(month)
            print(f"Country with most deaths in month {month}: {max_country} ({max_deaths} deaths)")
        except:
            print("Invalid month input")
    
    elif choice == '2':
        max_country, max_ratio = get_highest_death_ratio()
        print(f"Country with highest deaths to confirmed cases ratio overall: {max_country} (Ratio: {max_ratio:.4f})")
    
    elif choice == '3':
        max_date, max_cases = get_day_most_confirmed()
        print(f"Day with the most confirmed cases: {max_date.strftime('%Y-%m-%d')} ({max_cases} cases)")
    
    elif choice == '4':
        print("Exiting...")
        break
    
    else:
        print("Invalid choice. Please enter 1, 2, 3, or 4.")
