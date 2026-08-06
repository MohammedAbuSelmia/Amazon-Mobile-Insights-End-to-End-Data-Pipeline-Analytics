# Amazon Mobile Insights — End-to-End Data Pipeline & Analytics

This project analyzes Amazon mobile product data to extract actionable insights on **brand performance**, **pricing strategy**, and **customer satisfaction**. Raw, messy CSV data is cleaned and validated in Python, loaded into SQL Server through an automated ETL pipeline, then modeled and visualized in Power BI to support brand and pricing decisions.

---

## 🛠 Tech Stack & Tools
| Layer | Tools |
|---|---|
| **Data Cleaning & ETL** | Python (Pandas, NumPy, SQLAlchemy, pyodbc) |
| **Data Warehouse** | Microsoft SQL Server |
| **Visualization & Modeling** | Power BI (PBIP project format, DAX) |

---

##  Project Structure
```
├── Data processing and cleaning.py               # Python ETL script (clean → transform → load to SQL Server)
├── Mobile Brand Performance Insights.pbip         # Entry-point project file (opens in Power BI Desktop)
├── Mobile Brand Performance Insights.Report/      # Report definition (pages, visuals, layout, theme)
├── Mobile Brand Performance Insights.SemanticModel/ # Data model (tables, relationships, DAX measures)
└── README.md
```

This project uses the **PBIP (Power BI Project)** format instead of a single `.pbix` file, so the report and data model are stored as readable JSON/TMDL and tracked properly in Git, instead of one opaque binary.

---

##  Part 1 — Python: Data Cleaning & ETL

The script `Data processing and cleaning.py` takes the raw `Amazon_Unlocked_Mobile.csv` file and prepares it for analysis, then loads it straight into SQL Server.

**1. Connect to SQL Server**
- Builds a SQLAlchemy engine using `pyodbc` and a trusted (Windows Authentication) connection string, targeting the `Amazon_Mobile_Insights` database.

**2. Recover missing Brand Names**
- Missing `Brand Name` values are flagged as `unknown`.
- A custom function scans the `Product Name` text against a reference list of 19 major brands (Apple, Samsung, Huawei, Honor, Lenovo, LG, Sony, HTC, Nokia, Motorola, BlackBerry, Asus, Acer, Alcatel, ZTE, Google, Microsoft, OnePlus, BLU) to recover the correct brand from the product title whenever possible — instead of dropping the row or leaving it unusable.

**3. Clean the Price column**
- Strips currency symbols and thousands separators (`$`, `,`).
- Converts the column to `float`.
- Fills any remaining missing prices with the column's mean value.

**4. Handle Reviews & Review Votes**
- Missing `Reviews` are labeled `"Not comment"` instead of being dropped, preserving every row of the dataset.
- Missing `Review Votes` are imputed with a **grouped mean**, calculated per unique combination of `Product Name`, `Brand Name`, and `Price` — a much more accurate estimate than filling with one global average.

**5. Remove duplicates**
- `drop_duplicates()` is applied to ensure data integrity before the data is loaded.

**6. Load to SQL Server with an explicit schema**
- Each column is mapped to an appropriate SQL type before the load:
  - `Product Name` → `VARCHAR(2000)`
  - `Brand Name` → `VARCHAR(200)`
  - `Price` → `FLOAT`
  - `Reviews` → unbounded `VARCHAR`
  - `Review Votes` → `FLOAT`
- Data is inserted in batches (`chunksize=1000`) via `to_sql()` for reliable performance on large datasets.

---

##  Part 2 — Power BI: Modeling & Dashboard

The cleaned SQL Server table feeds a single-page Power BI report, **"Mobile Brand Performance Insights"**, built to answer: *How many products are performing well? Which brands lead or lag? How do price and rating relate to each other?*

### Data Model (Semantic Model)
Custom DAX measures were created to power the report, including:
- `Number_Of_Product` — total product count
- `Number_Product_Have_good_rate` — count of products with a good rating
- `Number_Of_Product_Have_bad_Rate` — count of products with a bad rating
- `Averge price` — average price per brand/product
- `Average_Rating` — average rating per brand/product

### Dashboard Components
**KPI Cards**
- **Number_Of_Product** — total products in the catalog
- **Number_Product_Have_good_rate** — products rated positively
- **Number_Of_Product_Have_bad_Rate** — products rated negatively

**Top 15 / Bottom 15 Brand charts**
- Two horizontal bar charts that rank brands by their `Average_Rating` (best-to-worst and worst-to-best), while displaying `Average price` as the bar length — giving a combined read on which brands rate best *and* what they typically cost.

**Brand & Product Pivot Table**
- A drillable table (`Brand Name` → `Product Name`) showing `Average price` and `Average_Rating` for each product, with row totals, so any brand can be expanded for a product-level view.

**Brand Slicer**
- A searchable brand list lets users filter the entire page down to one or several brands for focused analysis.

**Cross-filtering**
- The two Top 15 / Bottom 15 charts are configured to **not** filter each other (`NoFilter` interaction), so exploring one ranking doesn't distort the other.

---

##  How to Run
1. Install Python dependencies: `pip install pandas numpy sqlalchemy pyodbc`
2. Update `server_name`, `database_name`, and the CSV file path in `Data processing and cleaning.py` to match your environment.
3. Run the script: `python "Data processing and cleaning.py"`
4. Open `Mobile Brand Performance Insights.pbip` in Power BI Desktop (this loads both the Report and the Semantic Model) and refresh the data source to point to your SQL Server table.

---

##  Possible Next Steps
- Add a time/trend dimension if review dates become available.
- Build a sentiment score from the `Reviews` text column.
- Fix the minor naming inconsistencies in the data model (`Amzon_Mobile_Insights` → `Amazon_Mobile_Insights`, `Averge price` → `Average Price`) for cleaner documentation and easier maintenance.
- Automate the Power BI refresh on a schedule (Power BI Service / Gateway).
