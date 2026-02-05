# Datasource-Google Big Query

### Dashboard Link : https://app.powerbi.com/groups/me/reports/384d017e-e935-44dc-9e7d-1626c1a36de1/ReportSection

## Problem Statement

Managing and analyzing fragmented housing data across different sales types (Auction, Regular, etc.) presents significant latency and visualization challenges. The goal of this project was to architect a robust data pipeline from Google BigQuery to Power BI to transform millions of rows of raw transaction data into interactive insights. The dashboard addresses the need for real-time tracking of regional sales performance, allowing users to drill down into specific house types to understand the impact of inflation and interest rates on final purchase prices.

Key Themes from your images to include:

​To make it even more specific, you can mention these details found in your charts:
​Regional Variance: Zealand and Jutland lead in total sales volume, but price changes vary significantly.
​Price Disparity: The "Purchase Price vs. Offer Price" scatter plot shows how much negotiation room exists in the market.
​House Type Nuance: "Farms" carry the highest average purchase price (~2.7M) compared to "Summerhouses" (~1.2M).
​Sales Trends: There is a visible downward trend in YOY Sales Growth for auctions vs. family sales.


### Steps followed 

- Step 1 : Loading Data into Google BigQuery & connecting BigQuery to Power BI
- Step 2 :  Using SQL in BigQuery for Data understanding & transformations.
- Step 3 : Understanding & Cleaning the data using Power Query Editor.
- Step 4 : YOY Sales Growth (Calculate, Year, MAX, IF, BLANK DAX Functions).
  
for creating new measure following DAX expression was written;

    YOY Sales Growth = 
    VAR CurrYearSales =
          CALCULATE(SUM('Housing Data'[purchase_price]),
                  YEAR('Housing Data'[date (MM/DD/YYYY)])=YEAR(MAX('Housing Data'[date (MM/DD/YYYY)])))


    VAR Prevyearsales=
                  CALCULATE(SUM('Housing Data'[purchase_price]),
                  YEAR('Housing Data'[date (MM/DD/YYYY)])=YEAR(MAX('Housing Data'[date (MM/DD/YYYY)]))-1)


    RETURN
        IF(Prevyearsales<>0, (CurrYearSales-Prevyearsales)/Prevyearsales,BLANK())

A Line Chart was used to represent YOY Sales Growth :

"https://github.com/user-attachments/assets/5581603e-056a-47c9-beac-8af1d7817177"

- Step 5 : Adding the Offer Price Column & Scatter Plot

for creating new column following DAX expression was written;

    Offer Price = (100*'Housing Data'[purchase_price])/(100-'Housing Data'[%_change_between_offer_and_purchase])

A Scatter Chart was used to represent Offer Price:

https://github.com/user-attachments/assets/ca77b663-ce21-4b38-be63-a35a5dcdaa32

- Step 6 : Using MEDIANX DAX Function to create median sales price change by region chart 

for creating new Measure following DAX expression was written;

      Median Sale Price Chage = 
      VAR currmedianprice=
              MEDIANX(FILTER('Housing Data',YEAR('Housing Data'[date (MM/DD/YYYY)])=
              YEAR(MAX('Housing Data'[date (MM/DD/YYYY)]))),'Housing Data'[purchase_price])


      VAR premedianprice=
           MEDIANX(FILTER('Housing Data',YEAR('Housing Data'[date (MM/DD/YYYY)])=
           YEAR(MAX('Housing Data'[date (MM/DD/YYYY)]))-1),'Housing Data'[purchase_price])


      RETURN
       IF(premedianprice<>0,(currmedianprice-premedianprice)/premedianprice,BLANK())

A Bar Chart was used to represent   Median Sale Price Chage by Region:

https://github.com/user-attachments/assets/4f47fa77-a0af-43df-99c0-178bb79cfbef

- Step 7 : Adding Units Sold (CALCULATE, DISTINCTCOUNT, YEAR, QUARTER, MAX DAX Functions

for creating new Measure following DAX expression was written;

    Unit Sold in Latest Year & Quater = 
         CALCULATE(DISTINCTCOUNT('Housing Data'[house_id]),
         YEAR('Housing Data'[date (MM/DD/YYYY)])=YEAR(MAX('Housing Data'[date (MM/DD/YYYY)]))&& QUARTER('Housing Data'[date (MM/DD/YYYY)])=QUARTER(MAX('Housing Data'[date         (MM/DD/YYYY)])))

A Card Chart was used to represent Unit Sold in Latest Year & Quater:

https://github.com/user-attachments/assets/6b962113-e93d-4622-a363-1402ea4da43b

- Step 8 : Last 12 month Sales (CALCULATE, DATESINPERIOD & SUM DAX functions)

for creating new Measure following DAX expression was written;

      Last 12 Month Sales = CALCULATE(SUM('Housing Data'[purchase_price]),DATESINPERIOD('Housing Data'[date (MM/DD/YYYY)],MAX('Housing Data'[date (MM/DD/YYYY)]),-12,MONTH))

      
- Step 9 :Creating the Sales performance page

  
- Step 10 : Sales by Region (CALCULATE, SUM & ALLEXCEPT DAX Function)

  for creating new Measure following DAX expression was written;

      Sales by Region = CALCULATE(SUM('Housing Data'[purchase_price]),ALLEXCEPT('Housing Data','Housing Data'[region]))

A staced Bar Chart was used to represent Sales by Region :

  "https://github.com/user-attachments/assets/26a34f6c-c0ad-4f24-8eaa-10680ebe2872"
  
- Step 11 : Create TOTALYTD DAX Function & table visual

   for creating new Measure following DAX expression was written;

      Total YTD Sales = TOTALYTD(SUM('Housing Data'[purchase_price]),'Housing Data'[date (MM/DD/YYYY)])
  
- Step 12 : Adding the donut chart on sales performance page

A Donut Chart was used to represent  Average Price SQM by region

https://github.com/user-attachments/assets/bbba96eb-f607-48f2-a769-06ea80c920fb" 

- Step 13 : creating new Measure as Offer to SQM Price

   for creating new Measure following DAX expression was written;

      Offer to SQM Ration = DIVIDE(SUM('Housing Data'[Offer Price]),SUM('Housing Data'[sqm]))

  A staced Bar Chart was used to represent  Offer to SQM Ration :

  "https://github.com/user-attachments/assets/a86c0878-9ff7-4935-afa6-c694ce573557"

  
- Step 14 :Publishing the report to Power BI Service
  
- Step 15 :Creating & Publishing the report to New Workspace
- 
- Step 16 :Adding clustered bar chart to show Avg offer/purchase price comparison

  A Clustered Bar Chart was used to represent  Avg offer/purchase price comparison :

  "https://github.com/user-attachments/assets/c9b5f4e9-edaf-4667-b468-411d0f5c2912"

  
- Step 17 : Adding clustered bar chart to show AInflation/Interest/Yield Price by House Type

   A Clustered Bar Chart was used to represent AInflation/Interest/Yield Price by House Type:

  "https://github.com/user-attachments/assets/06106226-cd60-480c-ad44-8859462bfd89"
  

- Step 18 : Adding Line and Stacked Column chart to show Avg SQM/SQM_Price by House Type

   A  Line and Stacked Column chart was used to represent Avg SQM/SQM_Price by House Type:

  "https://github.com/user-attachments/assets/1ba3a5b2-94b6-4244-8aa1-1cda3d4ab20a"

 # Report Snapshot (Power BI DESKTOP)
 
- HOUSE MARKET OVERVIEW (Page 1)
  
  "https://github.com/user-attachments/assets/f0402ccf-4d08-40a4-8043-2cc56d3bb55e"

# Report Snapshot (Power BI DESKTOP)

- SALES PERFORMANCE (PAGE 2)

    "https://github.com/user-attachments/assets/3bed92d7-077b-40ea-97b9-adffcd19786e"

# Report Snapshot (Power BI DESKTOP)

 - HOUSE TYPE ANALISYS

    "https://github.com/user-attachments/assets/40c35db4-606c-48e2-bb02-b6b57ef11a7b" 


