# Sales-Data-analysis-powerbi
An end-to-end Power BI solution analyzing retail sales transactions. Features include Power Query ETL data profiling, a structured Star Schema data model with 1:Many relationships, and custom DAX measures isolating Top/Bottom product metrics and temporal trends. Visual interactions are engineered for controlled, layout-stable dynamic filtering.

# Retail Sales Performance Analysis

An end-to-end Business Intelligence solution built in Power BI Desktop to transform transactional sales data into actionable executive insights. This project addresses specific business requirements surrounding product performance, time-series trends, and interactive filtering control.
<img width="1124" height="627" alt="image" src="https://github.com/user-attachments/assets/44070046-83ff-4ca3-97d5-c0d116660afb" />
<img width="1105" height="624" alt="image" src="https://github.com/user-attachments/assets/eef9abc9-c8e8-4bde-9964-2490d894bf5e" />
<img width="1039" height="664" alt="image" src="https://github.com/user-attachments/assets/8c010dcb-fb7a-42f4-aec2-7b15baa6fbd7" />
<img width="1128" height="618" alt="image" src="https://github.com/user-attachments/assets/bcdab85d-4292-4c6f-80fa-926b3e209b37" />
<img width="1139" height="636" alt="image" src="https://github.com/user-attachments/assets/885577c2-b78f-40b0-a99b-48b8293426f2" />


## Business Requirements Addressed
* **Top/Bottom Analysis:** Dynamically isolates the Top 5 and Bottom 5 products based on Sales Volume, Quantity Sold, and Profitability.
* **Temporal Trends:** Evaluates macro-level sales fluctuations and cyclical performance across historical time horizons.
* **Interactive Control:** Restructures visual cross-filtering behaviors to ensure dimension-table slicers filter target visuals without breaking report layouts.
* **Advanced Metrics:** Implements custom business logic and conditional formatting using contextual DAX measures.

## Technical Implementation

### 1. Data ETL & Transformation (Power Query)
* Conducted data profiling to analyze column quality, value distribution, and identify anomalies.
* Executed schema cleaning, datatype formatting, and structural transformations to prepare tables for analytical modeling.

### 2. Data Modeling (Star Schema)
* Designed a standard Star Schema architecture optimizing query performance and engine efficiency.
* Established relationship structures using precise Primary/Foreign keys, explicit cardinality configurations (1:Many), and directional cross-filtering control.

### 3. Analytical Calculations (DAX)
* Authored custom Data Analysis Expressions (DAX) to evaluate conditional metrics and dynamic core KPIs.
* Standardized calculation logic to ensure performance scalability across high-density visuals.

### 4. Visual Engineering & Interaction
* Configured advanced Filter Panes to isolate scope without cluttering the canvas.
* Modified default visual **Edit Interactions** to govern specific filtering behaviors, ensuring static elements remain unimpacted during granular slicing.

## Repository Structure
* `/data` - Raw or sample source datasets used for the analysis (if applicable).
* `Sales_Data_Analysis.pbix` - The core Power BI project file containing the data model, DAX schema, and interactive report layout.

## How to Review the Project
1. Ensure Microsoft Power BI Desktop is installed on your local machine.
2. Clone this repository or download the `.pbix` file.
3. Open the file to review the Star Schema model view, DAX measures, and interactive reporting canvas.
