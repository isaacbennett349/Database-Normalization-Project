# Database-Normalization-Project
SQL Database
# Database Normalization Project

## Project Goal
The goal of this project was to take a raw, unorganized set of data and completely structure it using database normalization rules. By breaking the data down into separate, logical tables, the database is optimized for efficient data retrieval and trend analysis.

## Tools Used
* **Database Management System:** MySQL
* **Design Tool:** MySQL Workbench EER Diagram Modeler

## Database Structure & Schema Design
*(Below is the screenshot showing my active EER Diagram and table relationships)*

<img width="801" height="667" alt="image" src="https://github.com/user-attachments/assets/24a93040-407c-47f5-a35b-2b7eeed9a76c" />

The database consists of 4 main tables designed to track customer purchases and product inventory cleanly:
* **Customer Table:** Stores unique client profiles including `CustID` (Primary Key), Name, Address, and Phone Number.
* **Order Table:** Tracks transactions by connecting an `OrderID` to a specific customer using `Customer_CustID` as a Foreign Key.
* **Product Table:** Houses inventory items with a unique `ProductID`, Category classifications, and Descriptions.
* **Customer_has_Product Table:** Acts as a relational bridge table connecting customers directly to the specific products they purchased, including an `Amount` field.

## Key Relational Concepts Applied
* **Database Normalization:** Cleaned up redundant information by separating customers, orders, and products into their own isolated tables.
* **Foreign Key Constraints:** Created primary-to-foreign key connections (like linking `Customer` to `Order`) to ensure data cannot be deleted accidentally if it is connected to an active transaction.
