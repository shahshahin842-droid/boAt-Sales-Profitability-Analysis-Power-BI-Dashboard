boAt Sales & Profitability Analysis | Power BI Dashboard

An end-to-end Power BI project analysing 975,000 orders (Jan 2023 – Dec 2024) for the consumer-electronics brand boAt. It covers sales and profit performance, customer demographics, product and channel profitability, and delivery, cancellation and return operations through a 3-page interactive dashboard.

Tools: Power BI Desktop · Power Query (M) · DAX · Star-schema data modelling

BUSINESS PROBLEM

boAt sells across marketplaces, its own website, and offline retail, with heavy discounting and festive-season sales. Management needs to know:

Which products, categories, regions and channels drive revenue, and which drive profit?
Are high-volume channels actually profitable?
Who are the customers (age, gender, segment, tier) behind the sales?
How well is fulfilment working: delivery time, cancellations, returns, partner performance?
DASHBOARD OVERVIEW
Page	Focus	Key visuals
1. Sales & Profitability Overview	Headline KPIs and trends	KPI cards (Total Sales, Total Profit, Total Orders, Profit Margin, Avg Discount); Monthly Sales & Profit combo chart; Sales by Category, Region, Sales Channel, Payment Method; Customer Tier analysis by Region
2. Product & Customer Insights	What sells, and to whom	Top 5 Selling Products; Top 5 Profitable Products; Top 5 Profitable Categories; Sales by Gender, Age Band, Customer Segment; Active Customers, Top Product cards
3. Delivery & Operations	Fulfilment quality	Avg Delivery Days, Cancellation Rate, Return Rate, Total Quantity; Delivery Partner Performance; Delivery Days by Region; Partner Rating vs Profit (scatter); Cancellation Reasons (ribbon); Return Reasons (funnel)

Global slicers (all pages): Date / Year, Region, Product Category, Sales Channel, Festival Name.


DATA MODEL

Star schema with one fact table and four dimension tables, plus a custom date table.

Customer_Details ─┐
Product_Details  ─┼──< Sales_Data (fact)
Sales_Channel    ─┤
Delivery_Partner ─┘
date table (DAX) ── OrderDate
Table	Type	Rows	Description
Sales_Data	Fact	975,000	Order-level transactions (32 columns): quantity, MRP, discount, selling price, net sales, GST, COGS, shipping cost, profit, payment method, order status, cancellation/return reason, delivery days, festival flags
Customer_Details	Dimension	150,000	Gender, age band, segment, tier, city, state, region, preferred channel, signup date
Product_Details	Dimension	106	Category, sub-category, product name, MRP, cost price, launch year, hero-product flag, demand cluster
Sales_Channel	Dimension	7	Channel name/type/scope (Amazon, Flipkart, boAt website, Croma, Reliance Digital, local retail, …)
Delivery_Partner_Data	Dimension	180	Partner name, home city, region, vehicle type, rating, experience
date table	Calculated	—	Built with DAX CALENDAR from min–max OrderDate; Year, Month, Month Name, Quarter, Weekday, Weekend flag

Relationships: all many-to-one, single direction, from Sales_Data → CustomerID, ProductID, ChannelID, DeliveryPartnerID.

DATA PREPARATION (POWER QUERY)
Imported 5 CSV files and promoted headers
Set correct data types (Int64, decimal, date, text) for every column
Trimmed and cleaned text (Text.Trim, Text.Clean) in Gender, AgeBand, Region, City, PreferredChannel, Category, SubCategory, Brand, ChannelName, ChannelType, PartnerName, VehicleType
Replaced blanks in CancellationReason → "Not Cancelled" and ReturnReason → "Not Returned" so analysis categories are explicit
DAX MEASURES
Measure	Logic
Total Sales	SUM(Sales_Data[NetSales])
Total Profit	SUM(Sales_Data[Profit])
Total Quantity	SUM(Sales_Data[Quantity])
Total Orders	DISTINCTCOUNT(Sales_Data[SalesID])
Profit Margin	DIVIDE([Total Profit], [Total Sales]) * 100
Average Discount	AVERAGE(Sales_Data[DiscountPct])
Cancellation Rate	DIVIDE(CALCULATE(COUNTROWS(Sales_Data), Sales_Data[OrderStatus] = "Cancelled"), COUNTROWS(Sales_Data))
Return Rate	DIVIDE(CALCULATE(COUNTROWS(Sales_Data), Sales_Data[OrderStatus] = "Returned"), COUNTROWS(Sales_Data))
Average Delivery Days	AVERAGE(Sales_Data[DeliveryDays])
Active Customers	DISTINCTCOUNT(Sales_Data[CustomerID])
Top Product	TOPN(1, VALUES(Product_Details[ProductName]), CALCULATE(SUM(Sales_Data[NetSales])))
KEY INSIGHTS

(Figures below are computed on the full dataset, Jan 2023 – Dec 2024.)

KPI	Value
Net Sales	₹4.29 billion (≈ ₹428.6 Cr)
Profit	₹583 million (≈ ₹58.3 Cr)
Profit Margin	13.6%
Orders	975,000
Units Sold	1.10 million
Active Customers	143,509
Avg Delivery Time	2.07 days
Cancellation Rate	1.6%
Return Rate	4.7%
True Wireless Earbuds are the engine: 36% of sales and 44% of profit. A single product, boAt Airdopes 141, contributes about 21% of total sales.
Volume ≠ profit in marketplaces: Amazon and Flipkart bring ~53% of sales but earn only ~4% margin, versus ~27% at Croma, Reliance Digital and local retail, and ~18% on the boAt website.
Soundbars lose money: ₹563M in sales but a slightly negative profit (e.g. boAt Aavante Bar 3150), likely from heavy discounting and high logistics cost.
Regional concentration: North, West and South generate ~79% of sales; Central and East together are ~21%.
Digital-first buyers: UPI is the top payment method (~44% of sales); the 18–34 age bands drive ~69% of sales; males account for ~62%.
Festive effect: Big Festive Sale alone brings ~15.5% of sales.
Operations: South and West deliver fastest (~1.9 days); Central is slowest (~2.45 days). Changed mind is the leading return reason and Address issue the leading cancellation reason.
Growth is flat year on year (2023 → 2024 ≈ +0.5%), pointing to a need for new growth levers rather than only volume.
RECOMMENDATIONS
Shift marketing and inventory toward higher-margin channels (official website, Croma, Reliance Digital) and renegotiate marketplace discount/commission terms.
Review soundbar pricing, discounts and logistics cost, or reduce its marketplace exposure.
Protect and diversify the Airdopes line: it is a concentration risk.
Invest in Central and East regions and improve delivery times there.
Reduce cancellations with address validation and COD confirmation flows.
HOW TO RUN
Clone this repo and open MAIN_PROJECT.pbix in Power BI Desktop (Windows).
Place the five CSV files in a local folder (see /data).
In Power BI: Home → Transform data → Data source settings → Change Source, and point each CSV to your local path. The file was authored with the CSVs at a local C:\Users\...\DATA\archive\ folder.
Click Refresh.
REPOSITORY STRUCTURE
├── MAIN_PROJECT.pbix          # Power BI report
├── README.md
├── data/                      # source CSVs (or a link/note if too large)
├── screenshots/               # dashboard images
└── docs/
    └── data_dictionary.md     # optional: column definitions
AUTHOR

Mohamed Shahin K S MBA (Business Analytics), Presidency University, Bengaluru Kerala, India LinkedIn: add link · Email: add email

Note: the dataset appears to be simulated for learning/portfolio purposes; figures are not official boAt data.
