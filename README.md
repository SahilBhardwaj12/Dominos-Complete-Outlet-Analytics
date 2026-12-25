# Complete Outlet Analytics Dashboard (Power BI)

An end-to-end Power BI portfolio project built to analyze outlet-level sales, customer footfall, order operations, and staff scheduling using a simulated pizza-outlet dataset.

> **Data note:** This is a portfolio / learning project based on simulated data. It is not Domino's internal, confidential, or official business data, and it should not be presented as such.

## Project Overview

The report combines nine CSV-based business tables into one Power BI data model. Power Query is used for importing, typing, standardizing, and validating source data. DAX measures calculate revenue, orders, conversion, preparation and waiting time, and staff utilization. The final report contains three interactive pages.

The report is designed around a three-month reporting window (September–November 2026), with Date slicers used to explore the selected period.

## Business Objectives

The dashboard is designed to help answer these questions:

1. How is the outlet performing in revenue, order volume, average order value, and order completion?
2. How does customer footfall vary by hour and between weekdays and weekends?
3. What share of visitors place an order?
4. Which product categories contribute most to revenue?
5. Which individual products have the highest sales quantity or revenue?
6. How do average preparation time and waiting time vary by order type?
7. How do scheduled and on-duty staffing levels vary by hour?

## Dashboard Pages

### 1. Executive Overview

Provides a high-level summary of outlet performance through KPI cards and summary charts.

**Key metrics represented in the page include:** Total Revenue, Total Orders, Average Order Value, Completed Orders Count, Completed Orders Revenue, Cancelled Orders Count, Cancellation Rate, Previous Month Revenue, Month-over-Month Growth, Total Quantity Sold, Average Waiting Time, Orders Above 20 Min Prep, Long Prep Orders %, Total Staff Scheduled, Total Staff On Duty, Staff Utilization %, and Customer Conversion Rate.

**Visuals:**
- Monthly Revenue Trend (line chart)
- Order Status Breakdown (donut chart)
- Order Type Breakdown (donut chart)
- Top 5 Products by Revenue (clustered bar chart)
- Date range slicer

### 2. Customer Footfall Analysis

Focuses on visitor traffic and visitor-to-order conversion.

**KPI cards:**
- Total Visitors
- Visitors Who Ordered
- Customer Conversion Rate

**Visuals:**
- Hourly Footfall Trend (clustered column chart)
- Hourly Conversion Trend (line chart)
- Weekday vs Weekend Footfall (clustered column chart)
- Hourly Footfall Details (table containing Hour, Total Visitors, Visitors Who Ordered, and Customer Conversion Rate)
- Date range slicer

### 3. Sales & Operations Analysis

Combines product performance, order efficiency, and staffing analysis into one final page.

**KPI cards:**
- Total Quantity Sold
- Average Preparation Time
- Average Waiting Time
- Staff Utilization %

**Visuals:**
- Category-wise Revenue (donut chart)
- Top 10 Products by Quantity (clustered bar chart; Top N filter uses Total Quantity Sold)
- Preparation vs Recorded Waiting Time by Order Type (clustered column chart)
- Staff Scheduled vs On Duty by Hour (clustered column chart)
- Date range slicer

## Data Sources and Table Dictionary

The Power BI template contains nine business tables sourced from CSV files:

| Table | Purpose | Columns |
|---|---|---|
| `Customers` | Customer master data | `Customer_ID` (Text), `Customer_Name` (Text), `City` (Text), `Registration_Date` (Date) |
| `Orders` | Order header and order attributes | `Order_ID` (Text), `Customer_ID` (Text), `Outlet_ID` (Text), `Order_Date` (Date), `Order_Time` (Time), `Order_Type` (Text), `Payment_Method` (Text), `Order_Status` (Text) |
| `Order_Details` | Product-level order line items, quantity, unit price, and discount | `Order_ID` (Text), `Product_ID` (Text), `Quantity` (Whole number), `Unit_Price` (Decimal number), `Discount` (Whole number) |
| `Products` | Product catalogue and category attributes | `Product_ID` (Text), `Product_Name` (Text), `Category` (Text), `Sub_Category` (Text), `Standard_Price` (Whole number), `Is_Active` (Boolean) |
| `Outlets` | Outlet master data | `Outlet_ID` (Text), `Outlet_Name` (Text), `City` (Text), `State` (Text), `Outlet_Type` (Text) |
| `Date` | Calendar and weekday/weekend attributes | `Date` (Date), `Day` (Whole number), `Day_Name` (Text), `Month` (Text), `Month_Number` (Whole number), `Quarter` (Text), `Year` (Whole number), `Is_Weekend` (Boolean) |
| `Customer_Footfall` | Hourly visitor and ordering-visitor counts | `Date` (Date), `Hour` (Whole number), `Outlet_ID` (Text), `Total_Visitors` (Whole number), `Visitors_Who_Ordered` (Whole number) |
| `Order_Operations` | Order timestamps and preparation / waiting durations | `Order_ID` (Text), `Order_Placed_Time` (Time), `Preparation_Start_Time` (Time), `Order_Ready_Time` (Time), `Order_Completed_Time` (Time), `Prep_Time_Minutes` (Whole number), `Waiting_Time_Minutes` (Whole number) |
| `Staff_Scheduling` | Hourly staff scheduled and staff on duty | `Date` (Date), `Hour` (Whole number), `Outlet_ID` (Text), `Staff_Scheduled` (Whole number), `Staff_On_Duty` (Whole number) |


### Source files

The model's Power Query partitions reference these CSV file names:

- `Customers.csv`
- `Orders.csv`
- `Order_Details.csv`
- `Products.csv`
- `Outlets.csv`
- `Date.csv`
- `Customer_Footfall.csv`
- `Order_Operations.csv`
- `Staff_Scheduling.csv`

**Refresh note:** The uploaded `.pbit` stores local `File.Contents(...)` source paths under `D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\`. When opening the template on another computer, update the source paths in Power Query to the location of that computer's CSV files before refreshing.

## Data Model and Relationships

The model connects the nine business tables using the following keys:

| From table / column | To table / column | Purpose |
|---|---|---|
| `Orders[Customer_ID]` | `Customers[Customer_ID]` | Connects orders to customer attributes |
| `Order_Details[Order_ID]` | `Orders[Order_ID]` | Connects order lines to order headers |
| `Order_Details[Product_ID]` | `Products[Product_ID]` | Connects order lines to product attributes |
| `Order_Operations[Order_ID]` | `Orders[Order_ID]` | Connects operational timings to orders |
| `Orders[Outlet_ID]` | `Outlets[Outlet_ID]` | Connects orders to outlet attributes |
| `Customer_Footfall[Outlet_ID]` | `Outlets[Outlet_ID]` | Connects footfall to outlet attributes |
| `Staff_Scheduling[Outlet_ID]` | `Outlets[Outlet_ID]` | Connects staffing to outlet attributes |
| `Orders[Order_Date]` | `Date[Date]` | Enables date-based order analysis |
| `Customer_Footfall[Date]` | `Date[Date]` | Enables date-based footfall analysis |
| `Staff_Scheduling[Date]` | `Date[Date]` | Enables date-based staffing analysis |

The `Order_Operations[Order_ID]` to `Orders[Order_ID]` relationship is configured with **both-direction cross-filtering** in the supplied model. The other relationship keys are listed above as they appear in the template. Power BI also generated hidden local date-table metadata for automatic date hierarchies; these are not additional business CSV tables and are not included in the nine-table source list.

## Power Query (M) — Data Preparation

Power Query is used to import the CSV files, promote headers, assign data types, standardize text fields, and create temporary validation columns. Temporary validation columns are removed after checks so they do not remain in the final model.

### Main transformations by table

| Table | Power Query transformations present in the supplied template |
|---|---|
| `Customer_Footfall` | Promotes headers; assigns date, whole-number, and text types; creates a temporary `Footfall_Check` to flag missing ordered-visitor values or values greater than total visitors; removes the check column. |
| `Customers` | Promotes headers; assigns types; trims, cleans, and proper-cases `Customer_Name` and `City`. |
| `Date` | Promotes headers; assigns date, whole-number, text, and logical types; trims, cleans, and proper-cases `Day_Name` and `Month`. |
| `Order_Details` | Promotes headers; assigns text, whole-number, and decimal types. |
| `Order_Operations` | Promotes headers; assigns types; creates temporary time-sequence and preparation-duration validation columns (including overnight time handling); removes the temporary checks. |
| `Orders` | Promotes headers; assigns types; trims, cleans, and proper-cases order type, status, and payment method; replaces blank payment method labels with `Unknown`. |
| `Outlets` | Assigns initial text types, promotes headers, and assigns text types to the five outlet fields. |
| `Products` | Promotes headers; assigns types; trims, cleans, and proper-cases product name, category, and sub-category. |
| `Staff_Scheduling` | Promotes headers; assigns date, whole-number, and text types. |

**Validation note:** The supplied M queries include several `Table.SelectRows(..., each true)` steps. These are pass-through steps and do not remove records. The validation columns in `Customer_Footfall` and `Order_Operations` are added and then removed; they are checks, not retained output fields. Duplicate and blank audits performed during project work should be described as audit steps, not as automatic row-removal steps unless a corresponding removal operation is added to the query.

### Full Power Query M expressions

The following code is extracted from the uploaded Power BI template. The local CSV paths are retained as present in the template; replace the folder path when using the project on another machine.

<details>
<summary><strong>Customers</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Customers.csv"),[Delimiter=",", Columns=4, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Customer_ID", type text}, {"Customer_Name", type text}, {"City", type text}, {"Registration_Date", type date}}),
    #"Trimmed Text" = Table.TransformColumns(#"Changed Type",{{"Customer_Name", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Customer_Name", Text.Clean, type text}}),
    #"Capitalized Each Word" = Table.TransformColumns(#"Cleaned Text",{{"Customer_Name", Text.Proper, type text}}),
    #"Trimmed Text1" = Table.TransformColumns(#"Capitalized Each Word",{{"City", Text.Trim, type text}}),
    #"Cleaned Text1" = Table.TransformColumns(#"Trimmed Text1",{{"City", Text.Clean, type text}}),
    #"Capitalized Each Word1" = Table.TransformColumns(#"Cleaned Text1",{{"City", Text.Proper, type text}})
in
    #"Capitalized Each Word1"
```

</details>

<details>
<summary><strong>Orders</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Orders.csv"),[Delimiter=",", Columns=8, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Order_ID", type text}, {"Customer_ID", type text}, {"Outlet_ID", type text}, {"Order_Date", type date}, {"Order_Time", type time}, {"Order_Type", type text}, {"Payment_Method", type text}, {"Order_Status", type text}}),
    #"Capitalized Each Word" = Table.TransformColumns(#"Changed Type",{{"Order_Status", Text.Proper, type text}, {"Payment_Method", Text.Proper, type text}}),
    #"Trimmed Text" = Table.TransformColumns(#"Capitalized Each Word",{{"Order_Type", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Order_Type", Text.Clean, type text}}),
    #"Capitalized Each Word1" = Table.TransformColumns(#"Cleaned Text",{{"Order_Type", Text.Proper, type text}}),
    #"Trimmed Text1" = Table.TransformColumns(#"Capitalized Each Word1",{{"Order_Status", Text.Trim, type text}}),
    #"Cleaned Text1" = Table.TransformColumns(#"Trimmed Text1",{{"Order_Status", Text.Clean, type text}}),
    #"Capitalized Each Word2" = Table.TransformColumns(#"Cleaned Text1",{{"Order_Status", Text.Proper, type text}}),
    #"Trimmed Text2" = Table.TransformColumns(#"Capitalized Each Word2",{{"Payment_Method", Text.Trim, type text}}),
    #"Cleaned Text2" = Table.TransformColumns(#"Trimmed Text2",{{"Payment_Method", Text.Clean, type text}}),
    #"Capitalized Each Word3" = Table.TransformColumns(#"Cleaned Text2",{{"Payment_Method", Text.Proper, type text}}),
    #"Replaced Value" = Table.ReplaceValue(#"Capitalized Each Word3","blank","Unknown",Replacer.ReplaceText,{"Payment_Method"}),
    #"Replaced Value1" = Table.ReplaceValue(#"Replaced Value","(blank)","Unknown",Replacer.ReplaceText,{"Payment_Method"}),
    #"Replaced Value2" = Table.ReplaceValue(#"Replaced Value1","(blank)","Unknown",Replacer.ReplaceText,{"Payment_Method"}),
    #"Filtered Rows" = Table.SelectRows(#"Replaced Value2", each true),
    #"Replaced Value3" = Table.ReplaceValue(#"Filtered Rows","","Unknown",Replacer.ReplaceValue,{"Payment_Method"}),
    #"Filtered Rows1" = Table.SelectRows(#"Replaced Value3", each true)
in
    #"Filtered Rows1"
```

</details>

<details>
<summary><strong>Order_Details</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Order_Details.csv"),[Delimiter=",", Columns=5, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Order_ID", type text}, {"Product_ID", type text}, {"Quantity", Int64.Type}, {"Unit_Price", type number}, {"Discount", Int64.Type}}),
    #"Filtered Rows" = Table.SelectRows(#"Changed Type", each true)
in
    #"Filtered Rows"
```

</details>

<details>
<summary><strong>Products</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Products.csv"),[Delimiter=",", Columns=6, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Product_ID", type text}, {"Product_Name", type text}, {"Category", type text}, {"Sub_Category", type text}, {"Standard_Price", Int64.Type}, {"Is_Active", type logical}}),
    #"Trimmed Text" = Table.TransformColumns(#"Changed Type",{{"Product_Name", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Product_Name", Text.Clean, type text}}),
    #"Capitalized Each Word" = Table.TransformColumns(#"Cleaned Text",{{"Product_Name", Text.Proper, type text}}),
    #"Trimmed Text1" = Table.TransformColumns(#"Capitalized Each Word",{{"Category", Text.Trim, type text}}),
    #"Cleaned Text1" = Table.TransformColumns(#"Trimmed Text1",{{"Category", Text.Clean, type text}}),
    #"Capitalized Each Word1" = Table.TransformColumns(#"Cleaned Text1",{{"Category", Text.Proper, type text}}),
    #"Trimmed Text2" = Table.TransformColumns(#"Capitalized Each Word1",{{"Sub_Category", Text.Trim, type text}}),
    #"Cleaned Text2" = Table.TransformColumns(#"Trimmed Text2",{{"Sub_Category", Text.Clean, type text}}),
    #"Capitalized Each Word2" = Table.TransformColumns(#"Cleaned Text2",{{"Sub_Category", Text.Proper, type text}})
in
    #"Capitalized Each Word2"
```

</details>

<details>
<summary><strong>Outlets</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Outlets.csv"),[Delimiter=",", Columns=5, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Changed Type" = Table.TransformColumnTypes(Source,{{"Column1", type text}, {"Column2", type text}, {"Column3", type text}, {"Column4", type text}, {"Column5", type text}}),
    #"Promoted Headers" = Table.PromoteHeaders(#"Changed Type", [PromoteAllScalars=true]),
    #"Changed Type1" = Table.TransformColumnTypes(#"Promoted Headers",{{"Outlet_ID", type text}, {"Outlet_Name", type text}, {"City", type text}, {"State", type text}, {"Outlet_Type", type text}})
in
    #"Changed Type1"
```

</details>

<details>
<summary><strong>Date</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Date.csv"),[Delimiter=",", Columns=8, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Date", type date}, {"Day", Int64.Type}, {"Day_Name", type text}, {"Month", type text}, {"Month_Number", Int64.Type}, {"Quarter", type text}, {"Year", Int64.Type}, {"Is_Weekend", type logical}}),
    #"Trimmed Text" = Table.TransformColumns(#"Changed Type",{{"Day_Name", Text.Trim, type text}}),
    #"Cleaned Text" = Table.TransformColumns(#"Trimmed Text",{{"Day_Name", Text.Clean, type text}}),
    #"Capitalized Each Word" = Table.TransformColumns(#"Cleaned Text",{{"Day_Name", Text.Proper, type text}}),
    #"Trimmed Text1" = Table.TransformColumns(#"Capitalized Each Word",{{"Month", Text.Trim, type text}}),
    #"Cleaned Text1" = Table.TransformColumns(#"Trimmed Text1",{{"Month", Text.Clean, type text}}),
    #"Capitalized Each Word1" = Table.TransformColumns(#"Cleaned Text1",{{"Month", Text.Proper, type text}})
in
    #"Capitalized Each Word1"
```

</details>

<details>
<summary><strong>Customer_Footfall</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Customer_Footfall.csv"),[Delimiter=",", Columns=5, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Date", type date}, {"Hour", Int64.Type}, {"Outlet_ID", type text}, {"Total_Visitors", Int64.Type}, {"Visitors_Who_Ordered", Int64.Type}}),
    #"Added Custom" = Table.AddColumn(#"Changed Type", "Footfall_Check", each if [Visitors_Who_Ordered] = null then "Missing"
else if [Visitors_Who_Ordered] > [Total_Visitors] then "Invalid"
else "Valid"),
    #"Filtered Rows" = Table.SelectRows(#"Added Custom", each true),
    #"Removed Columns" = Table.RemoveColumns(#"Filtered Rows",{"Footfall_Check"})
in
    #"Removed Columns"
```

</details>

<details>
<summary><strong>Order_Operations</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Order_Operations.csv"),[Delimiter=",", Columns=7, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Order_ID", type text}, {"Order_Placed_Time", type time}, {"Preparation_Start_Time", type time}, {"Order_Ready_Time", type time}, {"Order_Completed_Time", type time}, {"Prep_Time_Minutes", Int64.Type}, {"Waiting_Time_Minutes", Int64.Type}}),
    #"Added Custom" = Table.AddColumn(#"Changed Type", "Time_Check", each if [Preparation_Start_Time] < [Order_Placed_Time] then "Invalid"
else if [Order_Ready_Time] < [Preparation_Start_Time] then "Invalid"
else if [Order_Completed_Time] <> null and [Order_Completed_Time] < [Order_Ready_Time] then "Invalid"
else "Valid"),
    #"Filtered Rows" = Table.SelectRows(#"Added Custom", each true),
    #"Removed Columns" = Table.RemoveColumns(#"Filtered Rows",{"Time_Check"}),
    #"Added Custom1" = Table.AddColumn(#"Removed Columns", "Time_Check", each let
    Placed = Time.Hour([Order_Placed_Time]) * 60
             + Time.Minute([Order_Placed_Time]),

    PrepRaw = Time.Hour([Preparation_Start_Time]) * 60
              + Time.Minute([Preparation_Start_Time]),

    ReadyRaw = Time.Hour([Order_Ready_Time]) * 60
               + Time.Minute([Order_Ready_Time]),

    CompletedRaw = Time.Hour([Order_Completed_Time]) * 60
                   + Time.Minute([Order_Completed_Time]),

    Prep = if PrepRaw < Placed then PrepRaw + 1440 else PrepRaw,
    Ready = if ReadyRaw < Placed then ReadyRaw + 1440 else ReadyRaw,
    Completed = if CompletedRaw < Placed then CompletedRaw + 1440 else CompletedRaw

in
    if Prep <= Ready and Ready <= Completed
    then "Valid"
    else "Invalid"),
    #"Filtered Rows1" = Table.SelectRows(#"Added Custom1", each true),
    #"Removed Columns1" = Table.RemoveColumns(#"Filtered Rows1",{"Time_Check"}),
    #"Added Custom2" = Table.AddColumn(#"Removed Columns1", "Prep_Time_check", each let
    Start = Time.Hour([Preparation_Start_Time]) * 60
            + Time.Minute([Preparation_Start_Time]),
    Ready = Time.Hour([Order_Ready_Time]) * 60
            + Time.Minute([Order_Ready_Time]),
    Actual = if Ready < Start
             then Ready + 1440 - Start
             else Ready - Start
in
    if Actual = [Prep_Time_Minutes]
    then "Valid"
    else "Invalid"),
    #"Filtered Rows2" = Table.SelectRows(#"Added Custom2", each true),
    #"Removed Columns2" = Table.RemoveColumns(#"Filtered Rows2",{"Prep_Time_check"})
in
    #"Removed Columns2"
```

</details>

<details>
<summary><strong>Staff_Scheduling</strong> — Power Query M</summary>

```powerquery
let
    Source = Csv.Document(File.Contents("D:\PowerBI_Projects\Complete_Outlet_Analytics_Raw_Datasets\Staff_Scheduling.csv"),[Delimiter=",", Columns=5, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{{"Date", type date}, {"Hour", Int64.Type}, {"Outlet_ID", type text}, {"Staff_Scheduled", Int64.Type}, {"Staff_On_Duty", Int64.Type}})
in
    #"Changed Type"
```

</details>


## DAX Measures

The following are the **22 measures stored in the uploaded `.pbit` model**. Names and expressions are reproduced from the model. No average staffing measures are present in this template; the staffing visual uses the two Total Staff measures.

### Orders

#### `Total Orders`

Counts distinct Order_ID values.

```dax
Total Orders = DISTINCTCOUNT(Orders[Order_ID])
```

#### `Cancelled Orders Count`

Counts distinct orders whose Order_Status is Cancelled.

```dax
Cancelled Orders Count = 
CALCULATE(
    DISTINCTCOUNT(Orders[Order_ID]),
    Orders[Order_Status] = "Cancelled"
)
```

#### `Cancellation Rate`

Divides cancelled orders by total orders; returns 0 when there are no orders.

```dax
Cancellation Rate = 
DIVIDE(
    [Cancelled Orders Count],
    [Total Orders],
    0
)
```

#### `Completed Orders Count`

Calculates Total Orders with an Order_Status filter of Completed.

```dax
Completed Orders Count = 
CALCULATE(
    [Total Orders],
    Orders[Order_Status] = "Completed"
)
```

### Order_Details

#### `Total Revenue`

Calculates line-level net revenue as quantity multiplied by unit price, less the row discount, then sums the result.

```dax
Total Revenue = 
SUMX(
    'Order_Details',
    ('Order_Details'[Quantity] * 'Order_Details'[Unit_Price])
    - 'Order_Details'[Discount]
)
```

#### `Average Order Value`

Divides total revenue by distinct total orders; returns 0 when there are no orders.

```dax
Average Order Value = 
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

#### `Total Quantity Sold`

Adds the quantity field across order-detail rows.

```dax
Total Quantity Sold = 
SUM('Order_Details'[Quantity])
```

#### `Completed Orders Revenue`

Calculates Total Revenue with an Order_Status filter of Completed.

```dax
Completed Orders Revenue = 
CALCULATE(
    [Total Revenue],
    Orders[Order_Status] = "Completed"
)
```

#### `Revenue % of Total`

Divides current revenue by revenue calculated with all Products filters removed.

```dax
Revenue % of Total = 
DIVIDE(
    [Total Revenue],
    CALCULATE(
        [Total Revenue],
        ALL(Products)
    ),
    0
)
```

#### `Previous Month Revenue`

Returns Total Revenue for the previous month using the Date table.

```dax
Previous Month Revenue = 
CALCULATE(
    [Total Revenue],
    PREVIOUSMONTH('Date'[Date])
)
```

#### `MoM Growth %`

Calculates the change from previous-month revenue divided by previous-month revenue.

```dax
MoM Growth % = 
DIVIDE(
    [Total Revenue] - [Previous Month Revenue],
    [Previous Month Revenue],
    0
)
```

### Customer_Footfall

#### `Total Visitors`

Adds visitor counts from the Customer_Footfall table in the current filter context.

```dax
Total Visitors = 
SUM('Customer_Footfall'[Total_Visitors])
```

#### `Visitors Who Ordered`

Adds the count of visitors who placed an order in the current filter context.

```dax
Visitors Who Ordered = 
SUM('Customer_Footfall'[Visitors_Who_Ordered])
```

#### `Customer Conversion Rate`

Divides visitors who ordered by total visitors; returns 0 when the denominator is zero.

```dax
Customer Conversion Rate = 
DIVIDE(
    [Visitors Who Ordered],
    [Total Visitors],
    0
)
```

### Order_Operations

#### `Average Preparation Time`

Returns the arithmetic average of Prep_Time_Minutes.

```dax
Average Preparation Time = 
AVERAGE('Order_Operations'[Prep_Time_Minutes])
```

#### `Average Waiting Time`

Returns the arithmetic average of Waiting_Time_Minutes.

```dax
Average Waiting Time = 
AVERAGE('Order_Operations'[Waiting_Time_Minutes])
```

#### `Orders Above 20 Min Prep`

Counts distinct operational order IDs where preparation time is greater than 20 minutes.

```dax
Orders Above 20 Min Prep = 
CALCULATE(
    DISTINCTCOUNT('Order_Operations'[Order_ID]),
    FILTER(
        'Order_Operations',
        'Order_Operations'[Prep_Time_Minutes] > 20
    )
)
```

#### `Long Prep Orders %`

Divides orders above 20 minutes preparation by Completed Orders Count.

```dax
Long Prep Orders % = 
DIVIDE(
    [Orders Above 20 Min Prep],
    [Completed Orders Count],
    0
)
```

### Products

#### `Product Revenue Rank`

Ranks product names by Total Revenue in descending order, using dense ranking.

```dax
Product Revenue Rank = 
RANKX(
    ALL(Products[Product_Name]),
    [Total Revenue],
    ,
    DESC,
    DENSE
)
```

### Staff_Scheduling

#### `Total Staff Scheduled`

Adds scheduled staff values in the current filter context.

```dax
Total Staff Scheduled = 
SUM('Staff_Scheduling'[Staff_Scheduled])
```

#### `Total Staff On Duty`

Adds on-duty staff values in the current filter context.

```dax
Total Staff On Duty = 
SUM('Staff_Scheduling'[Staff_On_Duty])
```

#### `Staff Utilization %`

Divides total staff on duty by total staff scheduled; returns 0 when scheduled staff is zero.

```dax
Staff Utilization % = 
DIVIDE(
    [Total Staff On Duty],
    [Total Staff Scheduled],
    0
)
```


### DAX functions used

- `SUM` — aggregates numeric columns.
- `SUMX` — iterates over order-detail rows and evaluates line-level net revenue.
- `DIVIDE` — performs division with an alternate result of zero when the denominator is zero.
- `DISTINCTCOUNT` — counts unique order IDs.
- `CALCULATE` — evaluates a measure under modified filter context.
- `FILTER` — creates a filtered table expression for long-preparation orders.
- `ALL` — removes product filters for the total-revenue denominator / ranking scope.
- `PREVIOUSMONTH` — shifts the date context to the previous month.
- `AVERAGE` — calculates average preparation and waiting durations.
- `RANKX` — assigns dense descending product revenue ranks.

## Business Logic and Metric Definitions

| Metric | Business logic |
|---|---|
| Total Revenue | Sum of `(Quantity × Unit_Price) − Discount` at order-line level. |
| Average Order Value | Total Revenue divided by distinct Total Orders. |
| Customer Conversion Rate | Visitors Who Ordered divided by Total Visitors. |
| Cancellation Rate | Cancelled Orders Count divided by Total Orders. |
| Completed Orders Revenue | Revenue filtered to orders with status `Completed`. |
| MoM Growth % | `(Current Month Revenue − Previous Month Revenue) ÷ Previous Month Revenue`. |
| Average Preparation Time | Average `Prep_Time_Minutes`. |
| Average Waiting Time | Average `Waiting_Time_Minutes`. |
| Long Prep Orders % | Orders with preparation above 20 minutes divided by Completed Orders Count, matching the stored measure definition. |
| Staff Utilization % | Total Staff On Duty divided by Total Staff Scheduled. |
| Revenue % of Total | Current Total Revenue divided by Total Revenue with all Products filters removed. |

**Interpretation caution:** `Total Staff Scheduled` and `Total Staff On Duty` are SUM measures. When grouped by Hour across a multi-day date range, they sum the hourly staffing records for all selected dates; they are not average headcount per hour or a distinct employee count. `Staff Utilization %` is the ratio of those two sums in the current filter context.

## Key Insights to Explore

Use the report to identify and document findings such as:

- Peak visitor hours and differences between weekday and weekend footfall.
- Hours with relatively high or low visitor-to-order conversion.
- Product categories contributing the most revenue.
- Top products by sales quantity and by revenue.
- Differences in preparation and waiting time across order types.
- Hours where scheduled and on-duty staffing totals diverge.
- Month-over-month revenue movement and order-status mix.

> Add specific numerical findings only after checking the final report with the intended date range. The `.pbit` is a Power BI template and does not include the source CSV row data, so this documentation does not invent performance results or rankings.

## Tools and Technologies

- **Power BI Desktop** — report creation, data modeling, visuals, and slicers.
- **Power Query (M)** — CSV ingestion, data type conversion, text standardization, and validation checks.
- **DAX** — business measures and time-based calculations.
- **CSV** — source data format.

## Project Structure

A suggested GitHub repository layout:

```text
Complete-Outlet-Analytics/
├── README.md
├── Dominos_Analytics_Project.pbix
├── data/
│   ├── Customers.csv
│   ├── Orders.csv
│   ├── Order_Details.csv
│   ├── Products.csv
│   ├── Outlets.csv
│   ├── Date.csv
│   ├── Customer_Footfall.csv
│   ├── Order_Operations.csv
│   └── Staff_Scheduling.csv
└── Screenshots/
    ├── 01_Executive_Overview.png
    ├── 02_Customer_Footfall.png
    └── 03_Sales_Operations.png
```

Only include the CSV files in a public repository if you have permission to share them. If the dataset is intended to remain separate, document how to obtain or place the files locally without committing them.

## Limitations and Assumptions

- The project uses simulated / sample outlet data for portfolio demonstration.
- The report model is based on CSV imports and local file paths; paths must be updated on another machine.
- The uploaded `.pbit` contains the report definition and semantic model metadata, but not the underlying CSV row data.
- Some Power Query validation steps create temporary check columns and remove them after evaluation; they do not automatically delete failing source rows in the current saved queries.
- Staff scheduled/on-duty measures are totals. A per-day average staffing analysis would require separate average measures if that becomes a reporting requirement.
- The `Long Prep Orders %` measure uses the stored numerator and denominator definitions shown above; interpret it with that filter logic in mind.

## How to Open the Project

1. Open `Dominos_Analytics_Project.pbit` in Power BI Desktop (or open the `.pbix` report if you are sharing the saved report file).
2. Update the CSV source folder paths in Power Query if they differ from the original machine.
3. Refresh the data.
4. Review the Date slicer and all three pages.

## Author

**Sahil Bharadwaj**  
Power BI | Power Query | DAX | Data Analytics
