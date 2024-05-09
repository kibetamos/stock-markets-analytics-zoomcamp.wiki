Question 1:

To find the total sum ($m) of 2023 filings that happened on Fridays:

    We scrape the IPO filings data for the year 2023.
    We filter the data to include only the filings that occurred on Fridays.
    Finally, we sum up the offering sizes of these filings to get the total sum ($m) of 2023 filings that happened on Fridays.

IPOs "Fixed days hold" strategy:
Question 2:

To find the optimal number of days X (between 1 and 30) where the 75% quantile growth is the highest:

    We calculate the growth for different holding periods ranging from 1 to 30 days.
    For each holding period, we calculate the 75th percentile of the growth.
    We identify the holding period where the 75th percentile growth is the highest.

Is Growth Concentrated in the Largest Stocks?
Question 3:

To get the share of days (percentage as an integer) when Large Stocks outperform the Largest stocks on growth_7d:

    We calculate the average daily growth_7d for Large Stocks and Largest Stocks.
    We compare the growth_7d of Large Stocks with that of Largest Stocks for each day.
    We count the number of days where Large Stocks outperform Largest Stocks and calculate the percentage.


