# Sports-Sales-Products
## Project Background
Addressing these questions: "Are there inventory trends that we should identify and monitor? Which months have sales increased? Which products produce the biggest revenue stream?"
Observing the dataset Sports and SportsSalesProducts we realize that the questions we can pose are important because they can address key aspects of inventory management and product selection which will benefit the company in areas as product assortment, pricing strategies, inventory and delivery planning ultimately impacting sales and revenue.
## Parameters and data collection
Orders table offers a wide range information about customer like ID, name, address, location; about orders like ID, product name, category, subcategory, quantity; about delivery like order date, ship date, shipping method and financial information like price, sales, profit, revenue and shipping cost, the primary key in this table is ID.The dataset is sufficient to do the preliminary analysis in order to answer the organizational challenge, for more accurate results more information is needed like stock levels, replenishment time, budget for inventory and marketing data about promotions and sales.
## Metrics directly correlated with sales
Analyzing ProductID and Sales we can see the most and least sold products resulting in identifying demands and inventory trends that the company should focus on. Also, is useful to know the region that has the most demands which can help with supply chain and shipping, this a preliminary analysis that can be expanded.
<img width="975" height="403" alt="image" src="https://github.com/user-attachments/assets/b0b4ff80-19fd-4fbf-992a-7a5ceb2a7970" />
Which months have sales increased? Analyzing Sales by Oder date/month is essential for effective inventory management, identifying and tracking these trends can help the company improve sales, organize marketing campaigns, optimize stock and respond quickly to customers’ demands.
<img width="817" height="346" alt="image" src="https://github.com/user-attachments/assets/09dcdbbd-8679-4c6f-993c-508681080d3b" />
Which products produce the biggest revenue stream? By analyzing ProductID we can identify which is the most and least popular products, identifying the products to focus on for inventory management, also an opportunity to research more into the least favorites products if is profitable for the company to keep inventory on them or just drop them.
<img width="975" height="396" alt="image" src="https://github.com/user-attachments/assets/1005f9d8-7927-49ca-a093-4243b8ee20b1" />
## Validation
The dataset is composed of four table, by looking in Column profiler we can observe that three of the table Orders, Products and Sales Orders have clean and usable data the columns are 100% valid, 0% errors, 0% empty. In the Sales Reps table again using Column profiler we can observe that the columns are 78% valid and have 22% empty rows meaning that the data is not accurate because of missing values and therefore is not useable.
Having accurate data to solve our organizational problems is crucial because it directly impacts making decisions, operations, customer satisfaction and profit. Having the incorrect data for ProductID can lead to inaccurate inventory which can lead to out of stock for some products and overstock for others, which means cash tied in inventory. Without accurate data on sales, pricing and discounting decisions are ineffective, leading to lost revenue and damaging the company. After merging a table in Power Bi is important to check for duplicates, missing data or consistency of data per column, data preparation and cleaning is a step that should never be omitted. 



