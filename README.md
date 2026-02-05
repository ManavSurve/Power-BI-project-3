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

![Image](https://github.com/user-attachments/assets/92d02457-548e-4c95-b5dc-48a63483e5e2)

- Step 5 : Adding the Offer Price Column & Scatter Plot

for creating new column following DAX expression was written;

    Offer Price = (100*'Housing Data'[purchase_price])/(100-'Housing Data'[%_change_between_offer_and_purchase])

A Scatter Chart was used to represent Offer Price:

![Image](https://github.com/user-attachments/assets/1a1b824d-8605-4929-9ffc-fa8fbda488d3)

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

![Image](https://github.com/user-attachments/assets/077d4d99-fc4f-4e15-9866-2d4ce66058c0)

- Step 7 : Adding Units Sold (CALCULATE, DISTINCTCOUNT, YEAR, QUARTER, MAX DAX Functions

for creating new Measure following DAX expression was written;

    Unit Sold in Latest Year & Quater = 
         CALCULATE(DISTINCTCOUNT('Housing Data'[house_id]),
         YEAR('Housing Data'[date (MM/DD/YYYY)])=YEAR(MAX('Housing Data'[date (MM/DD/YYYY)]))&& QUARTER('Housing Data'[date (MM/DD/YYYY)])=QUARTER(MAX('Housing Data'[date         (MM/DD/YYYY)])))

A Card Chart was used to represent Unit Sold in Latest Year & Quater:

![Image](https://github.com/user-attachments/assets/44f0ccde-80d5-4dfb-a24d-85bf02918a53)

- Step 8 : Last 12 month Sales (CALCULATE, DATESINPERIOD & SUM DAX functions)

for creating new Measure following DAX expression was written;

      Last 12 Month Sales = CALCULATE(SUM('Housing Data'[purchase_price]),DATESINPERIOD('Housing Data'[date (MM/DD/YYYY)],MAX('Housing Data'[date (MM/DD/YYYY)]),-12,MONTH))

      
- Step 9 :Creating the Sales performance page

  
- Step 10 : Sales by Region (CALCULATE, SUM & ALLEXCEPT DAX Function)

  for creating new Measure following DAX expression was written;

      Sales by Region = CALCULATE(SUM('Housing Data'[purchase_price]),ALLEXCEPT('Housing Data','Housing Data'[region]))

A staced Bar Chart was used to represent Sales by Region :

 ![Image](https://github.com/user-attachments/assets/e03ff335-1255-4d76-b829-001bb2bfa8d7)
  
- Step 11 : Create TOTALYTD DAX Function & table visual

   for creating new Measure following DAX expression was written;

      Total YTD Sales = TOTALYTD(SUM('Housing Data'[purchase_price]),'Housing Data'[date (MM/DD/YYYY)])
  
- Step 12 : Adding the donut chart on sales performance page

A Donut Chart was used to represent  Average Price SQM by region

![Image](https://github.com/user-attachments/assets/6a55de0e-15bb-4405-897a-db938852d638)

- Step 13 : creating new Measure as Offer to SQM Price

   for creating new Measure following DAX expression was written;

      Offer to SQM Ration = DIVIDE(SUM('Housing Data'[Offer Price]),SUM('Housing Data'[sqm]))

  A staced Bar Chart was used to represent  Offer to SQM Ration :

 ![Image](https://github.com/user-attachments/assets/851c0c08-dde1-44af-87c3-fcbe3249b924)

  
- Step 14 :Publishing the report to Power BI Service
  
- Step 15 :Creating & Publishing the report to New Workspace
- 
- Step 16 :Adding clustered bar chart to show Avg offer/purchase price comparison

  A Clustered Bar Chart was used to represent  Avg offer/purchase price comparison :

 ![Image](https://github.com/user-attachments/assets/4b64f45a-d741-47aa-9dfe-b6f838bbc5a5)
  
- Step 17 : Adding clustered bar chart to show AInflation/Interest/Yield Price by House Type

   A Clustered Bar Chart was used to represent AInflation/Interest/Yield Price by House Type:

![Image](https://github.com/user-attachments/assets/17340ab9-5b9f-4cfd-8f5e-4abc772d9b80)
  

- Step 18 : Adding Line and Stacked Column chart to show Avg SQM/SQM_Price by House Type

   A  Line and Stacked Column chart was used to represent Avg SQM/SQM_Price by House Type:

![Image](https://github.com/user-attachments/assets/584bfabb-5f52-49b0-80dc-4562256afc29)

 # Report Snapshot (Power BI DESKTOP)
 
- HOUSE MARKET OVERVIEW (Page 1)
  
 ![Image](https://github.com/user-attachments/assets/d88d12b2-9c7f-4ef4-beb5-f67ca5c350ba)

# Report Snapshot (Power BI DESKTOP)

- SALES PERFORMANCE (PAGE 2)

 ![Image](https://github.com/user-attachments/assets/c53214da-6de8-4319-95ad-ffc5d809243f)

# Report Snapshot (Power BI DESKTOP)

 - HOUSE TYPE ANALISYS

 ![Image](https://github.com/user-attachments/assets/7ad3e5d8-cc65-4811-8c48-091c0a12da10)

