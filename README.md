# E-Commerce Sales Data Cleaning & Analysis
 
## Project Overview
This project demonstrates a full data cleaning workflow on a messy e-commerce sales dataset, followed by visualization in Power BI.
 
## Dataset
- **Source**: Kaggle — Messy E-Commerce Sales Data
- **Size**: 103 rows × 11 columns
- **Columns**: ID, Customer_Name, Order_ID, Order_Date, Product, Category, Quantity, Price, Payment_Method, Status, Total
## Data Quality Issues Found
 
| Issue | Column | Count |
|---|---|---|
| Missing values | Total, Category, Quantity, Price | 32 cells |
| Mixed type (text in numeric) | Price | 4 rows (`abd`, `four hundred`, `300$`) |
| Inconsistent formatting | Category | Multiple (`Electronics`, `ELECTRONICS`, `electronics`) |
| Outliers | Price, Quantity | 2 rows (Price=10,000 & Quantity=-2) |
| Duplicate Order_ID | Order_ID | 3 duplicates |
| Calculation mismatch | Total ≠ Quantity × Price | 5 rows |
 
## Cleaning Process (Excel)
 
**1. Missing Values**
- `Price` — replaced with median using `=IF(OR(H2="",H2="-"), MEDIAN($H$2:$H$104), H2)`
- `Quantity` — replaced with mode using `=IF(OR(G2="",G2="-"), MODE($G$2:$G$104), G2)`
- `Total` — recalculated using `=IF(K2="", G2*H2, K2)`
- `Category` — filled with `"Unknown"`
**2. Mixed Type (Price column)**
- Non-numeric values detected using `=ISNUMBER(H2)`
- `abd` → null (uninterpretable)
- `four hundred` → 400 (manual correction)
- `300$` → 300 (symbol removed)
**3. Inconsistent Formatting**
- `Category` standardized to lowercase using `=LOWER(TRIM(F2))`
**4. Outliers**
- Row with `Price = 10,000` and `Quantity = -2` deleted (Blender — unrealistic price + negative quantity)
- Negative Price (`-100`) → null
**5. Duplicates**
- Removed duplicate `Order_ID` rows via Data tab → Remove Duplicates
## Visualization (Power BI)
- Donut chart — Payment method distribution
- Bar chart — Total revenue by payment method
- Table — Payment method × Order status breakdown
- Slicer — Filter by order status
## Key Insights
- Cash on Delivery is the most used payment method (32.32%)
- Credit Card has the lowest share (21.21%)
- Bank Transfer shows the highest cancellation rate
## Tools Used
- Microsoft Excel — Data cleaning
- Power BI Desktop — Visualization
## File Structure
```
ecommerce-data-cleaning/
├── data/
│   ├── messy_ecommerce_sales_data.csv    # original
│   └── cleaned_ecommerce_sales_data.csv  # after cleaning
├── powerbi/
│   └── ecommerce_dashboard.pbix
└── README.md
