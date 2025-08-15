# Bike Sales Performance Dashboard - Excel

## 🚴 Key Insights
- $1.2M total sales (23% QoQ growth in Q3)  
- Electronics category dominated (38% of revenue)  
- Houston outperformed other regions by 17% in conversion rate  
- 15% order cancellations linked to payment processing delays  

## 🛠️ How I Built It  
Data Cleaning 
- Standardized 5K+ orders across 3 regional spreadsheets  
- Fixed SKU mismatches (e.g., "BK-2023" vs "BKE2023")  

Analysis 
- Created dynamic pivot tables by category/region/quarter  
- Built conditional formatting to flag:  
  - Cancellations (red)  
  - High-value orders (green)  

Dashboard Features 
- Interactive **slicers** for date/category/location  
- Automated monthly sales reports with macros  

![Dashboard Preview](bike_dashboard.png)

## 📈 Business Impact  
1. Adjusted inventory for top-performing categories  
2. Implemented payment retry system → Reduced cancellations by 22%  
3. Redirected ad spend to Houston after performance discovery  

## 📂 Files  
- `Bike_Sales_Dashboard.xlsx` (Full interactive file)  
- `Raw_Data_Sample.xlsx` (Before cleaning)  

## 🔜 Next Steps  
1. Migrate to **Power BI** for real-time supplier data  
2. Add **Python scripts** for demand forecasting  
3. Build **dealer portal** for self-service analytics  
