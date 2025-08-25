.. code:: ipython3

    import pandas as pd
    import numpy as np
    import yfinance as yf
    import matplotlib.pyplot as plt
    import seaborn as sns
    
    from statsmodels.formula.api import ols
    
    import matplotlib.pyplot as plt
    
    
    import warnings
    warnings.filterwarnings("ignore", category=FutureWarning)

.. code:: ipython3

    #1.	List down global market indices:
    #a.	Nifty 50 
    #b.	Dow Jones Index
    #c.	Nasdaq
    #d.	Hang Seng
    #e.	Nikkei 225
    #f.	Dax
    
    #2.	Check symbols for each of the indices above (this can be found in yfinance) which will help you to fetch data for the last six years (from 1st January
    #2018 to 31st December 2024.)
    
    
    
    

.. code:: ipython3

    # List of tickers
    tickers = {
        "Nifty 50":"^NSEI",
        "Dow Jones": "^DJI",
        "Nasdaq": "^IXIC",
        "Hang Seng": "^HSI",
        "Nikkei 225": "^N225",
        "DAX": "^GDAXI"
    }
    
    # Date range
    start_date = "2018-01-01"
    end_date = "2024-10-31"
    
    # Download data for each index
    for name, ticker in tickers.items():
        print(f"Downloading data for {name}...")
        data = yf.download(ticker, start=start_date, end=end_date).round(2)
        data = data.reset_index()[['Date', 'Open', 'High', 'Low', 'Close']]
        
        # Save to CSV
        filename = f"{name.replace(' ', '_').lower()}_data.csv"
        data.to_csv(filename, index=False)
        print(f"Data for {name} saved to {filename}\n")
    


.. parsed-literal::

    Downloading data for Nifty 50...
    

.. parsed-literal::

    [*********************100%***********************]  1 of 1 completed
    [*********************100%***********************]  1 of 1 completed
    

.. parsed-literal::

    Data for Nifty 50 saved to nifty_50_data.csv
    
    Downloading data for Dow Jones...
    Data for Dow Jones saved to dow_jones_data.csv
    
    Downloading data for Nasdaq...
    

.. parsed-literal::

    [*********************100%***********************]  1 of 1 completed
    [*********************100%***********************]  1 of 1 completed
    

.. parsed-literal::

    Data for Nasdaq saved to nasdaq_data.csv
    
    Downloading data for Hang Seng...
    Data for Hang Seng saved to hang_seng_data.csv
    
    Downloading data for Nikkei 225...
    

.. parsed-literal::

    [*********************100%***********************]  1 of 1 completed
    [*********************100%***********************]  1 of 1 completed

.. parsed-literal::

    Data for Nikkei 225 saved to nikkei_225_data.csv
    
    Downloading data for DAX...
    Data for DAX saved to dax_data.csv
    
    

.. parsed-literal::

    
    

.. code:: ipython3

    #4.	Add USA VIX data for Six years (Volatility Index- Fear Factor)
    ticker = "^VIX"
    
    # Define the date range (last six years)
    start_date = "2019-01-01" 
    end_date = "2024-10-31"    
    vix_data = yf.download(ticker, start=start_date, end=end_date).round(2)
    vix_data = vix_data.reset_index()[['Date', 'Open', 'High', 'Low', 'Close']]
    
    # Save to CSV
    vix_data.to_csv("usa_vix_data.csv", index=False)
    print(vix_data)
    


.. parsed-literal::

    [*********************100%***********************]  1 of 1 completed

.. parsed-literal::

    Price                       Date   Open   High    Low  Close
    Ticker                             ^VIX   ^VIX   ^VIX   ^VIX
    0      2019-01-02 00:00:00+00:00  27.54  28.53  23.05  23.22
    1      2019-01-03 00:00:00+00:00  25.68  26.60  24.05  25.45
    2      2019-01-04 00:00:00+00:00  24.36  24.48  21.19  21.38
    3      2019-01-07 00:00:00+00:00  22.06  22.71  20.91  21.40
    4      2019-01-08 00:00:00+00:00  20.96  22.03  20.09  20.47
    ...                          ...    ...    ...    ...    ...
    1463   2024-10-24 00:00:00+00:00  18.87  20.24  18.63  19.08
    1464   2024-10-25 00:00:00+00:00  19.22  20.51  18.23  20.33
    1465   2024-10-28 00:00:00+00:00  19.11  19.88  18.91  19.80
    1466   2024-10-29 00:00:00+00:00  19.75  20.53  19.06  19.34
    1467   2024-10-30 00:00:00+00:00  19.33  20.44  19.30  20.35
    
    [1468 rows x 5 columns]
    

.. parsed-literal::

    
    

.. code:: ipython3

    #5.	Calculate daily returns based on close prices of each index: ( Yt-Yt-1)/(Yt-1)  * 100
    import pandas as pd
    
    # List of files
    files = [
        "nifty_50_data.csv",
        "dow_jones_data.csv",
        "nasdaq_data.csv",
        "hang_seng_data.csv",
        "nikkei_225_data.csv",
        "dax_data.csv",
        "usa_vix_data.csv"
    ]
    
    # Loop through each file
    for file in files:
        print(f"Processing {file}...")
        
        # Load the data
        data = pd.read_csv(file)
        
        # Convert the 'Close' column to numeric, coercing errors
        data['Close'] = pd.to_numeric(data['Close'], errors='coerce')
        
        # Drop rows with NaN in the 'Close' column
        data = data.dropna(subset=['Close'])
        
        # Calculate daily returns
        data['Daily_Return'] = data['Close'].pct_change() * 100  # Percentage change formula
        
        # Save the updated data with returns
        updated_file = file.replace(".csv", "_with_returns.csv")
        data.to_csv(updated_file, index=False)
        print(f"Daily returns added and saved to {updated_file}\n")
    


.. parsed-literal::

    Processing nifty_50_data.csv...
    Daily returns added and saved to nifty_50_data_with_returns.csv
    
    Processing dow_jones_data.csv...
    Daily returns added and saved to dow_jones_data_with_returns.csv
    
    Processing nasdaq_data.csv...
    Daily returns added and saved to nasdaq_data_with_returns.csv
    
    Processing hang_seng_data.csv...
    Daily returns added and saved to hang_seng_data_with_returns.csv
    
    Processing nikkei_225_data.csv...
    Daily returns added and saved to nikkei_225_data_with_returns.csv
    
    Processing dax_data.csv...
    Daily returns added and saved to dax_data_with_returns.csv
    
    Processing usa_vix_data.csv...
    Daily returns added and saved to usa_vix_data_with_returns.csv
    
    

.. code:: ipython3

    #5 Calculate daily returns based on close prices of each index: ( Yt-Yt-1)/(Yt-1)  * 100
    #Nify 50 daily return
    nifty_50_data['Daily_Return'] = nifty_50_data['Close'].pct_change() * 100  # Percentage change formula
    
    # Display the data with daily returns
    print(nifty_50-data[['Date', 'Close', 'Daily_Return']])


::


    ---------------------------------------------------------------------------

    NameError                                 Traceback (most recent call last)

    Cell In[7], line 3
          1 #5 Calculate daily returns based on close prices of each index: ( Yt-Yt-1)/(Yt-1)  * 100
          2 #Nify 50 daily return
    ----> 3 nifty_50_data['Daily_Return'] = nifty_50_data['Close'].pct_change() * 100  # Percentage change formula
          5 # Display the data with daily returns
          6 print(nifty_50-data[['Date', 'Close', 'Daily_Return']])
    

    NameError: name 'nifty_50_data' is not defined


.. code:: ipython3

    #6.Check if daily returns follow a normal distribution
    import pandas as pd
    import scipy.stats as stats
    import matplotlib.pyplot as plt
    import seaborn as sns
    
    # List of updated files
    files = [
        "nifty_50_data_with_returns.csv",
        "dow_jones_data_with_returns.csv",
        "nasdaq_data_with_returns.csv",
        "hang_seng_data_with_returns.csv",
        "nikkei_225_data_with_returns.csv",
        "dax_data_with_returns.csv",
        "usa_vix_data_with_returns.csv"
    ]
    
    # Loop through each file
    for file in files:
        print(f"Analyzing {file}...")
        
        # Load the data
        data = pd.read_csv(file)
        
        # Check if 'Daily_Return' column exists
        if 'Daily_Return' not in data.columns:
            print(f"'Daily_Return' column not found in {file}. Skipping...\n")
            continue
        
        # Drop NaN values in 'Daily_Return'
        daily_returns = data['Daily_Return'].dropna()
        
        # Test for normality using Shapiro-Wilk test
        shapiro_stat, shapiro_p = stats.shapiro(daily_returns)
        print(f"Shapiro-Wilk Test for {file}: W = {shapiro_stat:.4f}, p = {shapiro_p:.4f}")
        
        # Visual inspection with a histogram and Q-Q plot
        plt.figure(figsize=(10, 5))
        
        # Histogram
        plt.subplot(1, 2, 1)
        sns.histplot(daily_returns, kde=True, bins=30, color='blue')
        plt.title(f"Histogram of Daily Returns ({file})")
        
        # Q-Q Plot
        plt.subplot(1, 2, 2)
        stats.probplot(daily_returns, dist="norm", plot=plt)
        plt.title(f"Q-Q Plot ({file})")
        
        plt.tight_layout()
        plt.show()


.. parsed-literal::

    Analyzing nifty_50_data_with_returns.csv...
    Shapiro-Wilk Test for nifty_50_data_with_returns.csv: W = 0.8637, p = 0.0000
    


.. image:: output_6_1.png


.. parsed-literal::

    Analyzing dow_jones_data_with_returns.csv...
    Shapiro-Wilk Test for dow_jones_data_with_returns.csv: W = 0.8429, p = 0.0000
    


.. image:: output_6_3.png


.. parsed-literal::

    Analyzing nasdaq_data_with_returns.csv...
    Shapiro-Wilk Test for nasdaq_data_with_returns.csv: W = 0.9384, p = 0.0000
    


.. image:: output_6_5.png


.. parsed-literal::

    Analyzing hang_seng_data_with_returns.csv...
    Shapiro-Wilk Test for hang_seng_data_with_returns.csv: W = 0.9680, p = 0.0000
    


.. image:: output_6_7.png


.. parsed-literal::

    Analyzing nikkei_225_data_with_returns.csv...
    Shapiro-Wilk Test for nikkei_225_data_with_returns.csv: W = 0.9314, p = 0.0000
    


.. image:: output_6_9.png


.. parsed-literal::

    Analyzing dax_data_with_returns.csv...
    Shapiro-Wilk Test for dax_data_with_returns.csv: W = 0.8981, p = 0.0000
    


.. image:: output_6_11.png


.. parsed-literal::

    Analyzing usa_vix_data_with_returns.csv...
    Shapiro-Wilk Test for usa_vix_data_with_returns.csv: W = 0.8758, p = 0.0000
    


.. image:: output_6_13.png


.. code:: ipython3

    #All indicies seem to be following a normal distribution as observed in the QQ plots with a few outliers each having a p value of 0.00

.. code:: ipython3

    #7.Rename variables in each file (Example: Nifty50_Open,Nifty50_Adjclose)
    import pandas as pd
    
    # List of filenames and corresponding index names for prefixing
    files = [
        ("nifty_50_data_with_returns.csv", "Nifty50"),
        ("dow_jones_data_with_returns.csv", "DowJones"),
        ("nasdaq_data_with_returns.csv", "Nasdaq"),
        ("hang_seng_data_with_returns.csv", "HangSeng"),
        ("nikkei_225_data_with_returns.csv", "Nikkei225"),
        ("dax_data_with_returns.csv", "DAX"),
        ("usa_vix_data_with_returns.csv", "USAVIX")
    ]
    
    # Loop through each file
    for file, index_name in files:
        # Load the data
        data = pd.read_csv(file)
        
        # Rename columns with a prefix (excluding 'Date' as it doesn't need renaming)
        new_columns = {col: f"{index_name}_{col}" if col != "Date" else col for col in data.columns}
        
        # Rename the columns
        data.rename(columns=new_columns, inplace=True)
        
        # Save the updated file (you can overwrite or save as a new file)
        updated_file = file.replace(".csv", "_with_renamed_columns.csv")
        data.to_csv(updated_file, index=False)
        
        # Display the renamed columns to confirm
        print(f"Updated columns in {file}:")
        print(data.columns)
        print("\n" + "-"*50 + "\n")
    


.. parsed-literal::

    Updated columns in nifty_50_data_with_returns.csv:
    Index(['Date', 'Nifty50_Open', 'Nifty50_High', 'Nifty50_Low', 'Nifty50_Close',
           'Nifty50_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    Updated columns in dow_jones_data_with_returns.csv:
    Index(['Date', 'DowJones_Open', 'DowJones_High', 'DowJones_Low',
           'DowJones_Close', 'DowJones_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    Updated columns in nasdaq_data_with_returns.csv:
    Index(['Date', 'Nasdaq_Open', 'Nasdaq_High', 'Nasdaq_Low', 'Nasdaq_Close',
           'Nasdaq_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    Updated columns in hang_seng_data_with_returns.csv:
    Index(['Date', 'HangSeng_Open', 'HangSeng_High', 'HangSeng_Low',
           'HangSeng_Close', 'HangSeng_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    Updated columns in nikkei_225_data_with_returns.csv:
    Index(['Date', 'Nikkei225_Open', 'Nikkei225_High', 'Nikkei225_Low',
           'Nikkei225_Close', 'Nikkei225_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    Updated columns in dax_data_with_returns.csv:
    Index(['Date', 'DAX_Open', 'DAX_High', 'DAX_Low', 'DAX_Close',
           'DAX_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    Updated columns in usa_vix_data_with_returns.csv:
    Index(['Date', 'USAVIX_Open', 'USAVIX_High', 'USAVIX_Low', 'USAVIX_Close',
           'USAVIX_Daily_Return'],
          dtype='object')
    
    --------------------------------------------------
    
    

.. code:: ipython3

    #8.Merge all the above files with outer join (note that holidays are different globally)
    import pandas as pd
    
    # List of filenames
    files = [
        "nifty_50_data_with_returns_with_renamed_columns.csv",
        "dow_jones_data_with_returns_with_renamed_columns.csv",
        "nasdaq_data_with_returns_with_renamed_columns.csv",
        "hang_seng_data_with_returns_with_renamed_columns.csv",
        "nikkei_225_data_with_returns_with_renamed_columns.csv",
        "dax_data_with_returns_with_renamed_columns.csv",
        "usa_vix_data_with_returns_with_renamed_columns.csv"
    ]
    
    # Initializing an empty DataFrame to store the merged data
    merged_data = pd.DataFrame()
    
    # Looping through the files and mergeing
    for file in files:
        # Load the file
        data = pd.read_csv(file)
        
        # Merging with the existing DataFrame using an outer join on 'Date'
        if merged_data.empty:
            merged_data = data  
        else:
            merged_data = pd.merge(merged_data, data, on="Date", how="outer")
    
    # Sort the data by Date
    merged_data.sort_values(by="Date", inplace=True)
    
    # Reset the index after sorting
    merged_data.reset_index(drop=True, inplace=True)
    
    # Saving the merged data to a new CSV file
    merged_data.to_csv("merged_global_indices.csv", index=False)
    
    # Display the shape and preview of the merged dataset
    print("Merged data shape:", merged_data.shape)
    print(merged_data.head())
    


.. parsed-literal::

    Merged data shape: (1781, 36)
                            Date  Nifty50_Open  Nifty50_High  Nifty50_Low  \
    0  2018-01-02 00:00:00+00:00      10477.55       10495.2     10404.65   
    1  2018-01-03 00:00:00+00:00      10482.65       10503.6     10429.55   
    2  2018-01-04 00:00:00+00:00      10469.40       10513.0     10441.45   
    3  2018-01-05 00:00:00+00:00      10534.25       10566.1     10520.10   
    4  2018-01-08 00:00:00+00:00      10591.70       10631.2     10588.55   
    
       Nifty50_Close  Nifty50_Daily_Return  DowJones_Open  DowJones_High  \
    0       10442.20                   NaN       24809.35       24864.19   
    1       10443.20              0.009577       24850.45       24941.92   
    2       10504.80              0.589858       24964.86       25105.96   
    3       10558.85              0.514527       25114.92       25299.79   
    4       10623.60              0.613230       25308.40       25311.99   
    
       DowJones_Low  DowJones_Close  ...  DAX_Open  DAX_High   DAX_Low  DAX_Close  \
    0      24741.70        24824.01  ...  12897.69  12924.16  12745.15   12871.39   
    1      24825.55        24922.68  ...  12916.18  13023.59  12893.05   12978.21   
    2      24963.27        25075.13  ...  13065.98  13208.35  13062.67   13167.89   
    3      25112.01        25295.87  ...  13219.11  13332.80  13219.11   13319.64   
    4      25235.41        25283.00  ...  13399.62  13407.82  13334.16   13367.78   
    
       DAX_Daily_Return  USAVIX_Open  USAVIX_High  USAVIX_Low  USAVIX_Close  \
    0               NaN          NaN          NaN         NaN           NaN   
    1          0.829903          NaN          NaN         NaN           NaN   
    2          1.461527          NaN          NaN         NaN           NaN   
    3          1.152425          NaN          NaN         NaN           NaN   
    4          0.361421          NaN          NaN         NaN           NaN   
    
       USAVIX_Daily_Return  
    0                  NaN  
    1                  NaN  
    2                  NaN  
    3                  NaN  
    4                  NaN  
    
    [5 rows x 36 columns]
    

.. code:: ipython3

    #9.Impute missing data using LOCF(Last Observation carried forward) method
    import pandas as pd
    
    # Load the merged data
    merged_data = pd.read_csv("merged_global_indices.csv")
    
    # Apply LOCF (Last Observation Carried Forward) to impute missing values
    merged_data.fillna(method='ffill', inplace=True)
    
    #applying Backward Fill (BFill) to fill any leading NaN values at the start of the dataset
    merged_data.fillna(method='bfill', inplace=True)
    
    # Saving the imputed dataset to a new CSV file
    merged_data.to_csv("merged_global_indices_imputed.csv", index=False)
    
    # Displaying the shape and preview of the imputed dataset
    print("Imputed data shape:", merged_data.shape)
    print(merged_data.head())


.. parsed-literal::

    Imputed data shape: (1781, 36)
                            Date  Nifty50_Open  Nifty50_High  Nifty50_Low  \
    0  2018-01-02 00:00:00+00:00      10477.55       10495.2     10404.65   
    1  2018-01-03 00:00:00+00:00      10482.65       10503.6     10429.55   
    2  2018-01-04 00:00:00+00:00      10469.40       10513.0     10441.45   
    3  2018-01-05 00:00:00+00:00      10534.25       10566.1     10520.10   
    4  2018-01-08 00:00:00+00:00      10591.70       10631.2     10588.55   
    
       Nifty50_Close  Nifty50_Daily_Return  DowJones_Open  DowJones_High  \
    0       10442.20              0.009577       24809.35       24864.19   
    1       10443.20              0.009577       24850.45       24941.92   
    2       10504.80              0.589858       24964.86       25105.96   
    3       10558.85              0.514527       25114.92       25299.79   
    4       10623.60              0.613230       25308.40       25311.99   
    
       DowJones_Low  DowJones_Close  ...  DAX_Open  DAX_High   DAX_Low  DAX_Close  \
    0      24741.70        24824.01  ...  12897.69  12924.16  12745.15   12871.39   
    1      24825.55        24922.68  ...  12916.18  13023.59  12893.05   12978.21   
    2      24963.27        25075.13  ...  13065.98  13208.35  13062.67   13167.89   
    3      25112.01        25295.87  ...  13219.11  13332.80  13219.11   13319.64   
    4      25235.41        25283.00  ...  13399.62  13407.82  13334.16   13367.78   
    
       DAX_Daily_Return  USAVIX_Open  USAVIX_High  USAVIX_Low  USAVIX_Close  \
    0          0.829903        27.54        28.53       23.05         23.22   
    1          0.829903        27.54        28.53       23.05         23.22   
    2          1.461527        27.54        28.53       23.05         23.22   
    3          1.152425        27.54        28.53       23.05         23.22   
    4          0.361421        27.54        28.53       23.05         23.22   
    
       USAVIX_Daily_Return  
    0              9.60379  
    1              9.60379  
    2              9.60379  
    3              9.60379  
    4              9.60379  
    
    [5 rows x 36 columns]
    

.. code:: ipython3

    #10.Create indicator variable for “Quarter”
    merged_data = pd.read_csv("merged_global_indices_imputed.csv")
    
    merged_data['Date'] = pd.to_datetime(merged_data['Date'])
    
    # Creating a new column for the quarter
    merged_data['Quarter'] = merged_data['Date'].dt.quarter
    
    merged_data.to_csv("merged_global_indices_with_quarters.csv", index=False)
    
    print(merged_data[['Date', 'Quarter']].head())


.. parsed-literal::

                           Date  Quarter
    0 2018-01-02 00:00:00+00:00        1
    1 2018-01-03 00:00:00+00:00        1
    2 2018-01-04 00:00:00+00:00        1
    3 2018-01-05 00:00:00+00:00        1
    4 2018-01-08 00:00:00+00:00        1
    

.. code:: ipython3

    #11.Create indicator variable for “Month”
    import pandas as pd
    
    merged_data = pd.read_csv("merged_global_indices_with_quarters.csv")
    
    merged_data['Date'] = pd.to_datetime(merged_data['Date'])
    
    #creating a column for month
    merged_data['Month'] = merged_data['Date'].dt.month
    
    merged_data.to_csv("merged_global_indices_with_months.csv", index=False)
    
    print(merged_data[['Date', 'Month']].head())
    


.. parsed-literal::

                           Date  Month
    0 2018-01-02 00:00:00+00:00      1
    1 2018-01-03 00:00:00+00:00      1
    2 2018-01-04 00:00:00+00:00      1
    3 2018-01-05 00:00:00+00:00      1
    4 2018-01-08 00:00:00+00:00      1
    

