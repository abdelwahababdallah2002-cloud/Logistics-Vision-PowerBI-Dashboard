\# 🚚 Logistics Vision — Operations \& Performance Dashboard



An interactive \*\*Power BI\*\* dashboard that gives a unified view of shipments, fleet performance, delivery times, and operating costs across the supply chain.



!\[Dashboard Preview](screenshots/home.png)



\## 📌 Project Overview

Logistics Vision helps a logistics company track KPIs, spot delivery delays early, and make faster data-driven decisions. The report includes multiple pages with navigation buttons between them.



Built on \*\*14 related tables\*\* (\~170K delivery events, 85K trips) using a star-schema model, Power Query ETL, and \*\*100+ DAX measures\*\*.



\## 📊 Key KPIs

| Metric | Value |

|---|---|

| Total Revenue | $299M |

| Net Profit | $141M |

| Net Profit Margin | 47.29% |

| Cost Per Mile | $1.29 |

| On-Time Delivery % | 33.28% |

| Total Trips | 85K |

| Late Deliveries | 57K |

| Total Miles | 122M |



\## 🔍 Key Insights

\- Only \~33% of deliveries are on time, with 57K late deliveries out of 85K trips.

\- Los Angeles is the top destination city by trips.

\- Detention hours are concentrated in a few facilities (Phoenix, Philadelphia, Omaha).



\## ✅ Data Validation \& Audit

I audited the model and fixed four data-validation defects:

\- Rows dropped in Power Query

\- Double-counted fuel cost

\- Omitted labour cost

\- <!-- اكتب هنا الـ defect الرابع -->



After the fixes, the reported \*\*net margin was corrected from 65% to 47.3%\*\*.



\## 🛠️ Tools \& Techniques

\- Power BI (star schema, DAX, Power Query ETL)

\- Data cleaning \& validation

\- KPI design and interactive dashboards

\- Custom dark theme and navigation buttons



\## 📁 Repository Structure

```

├── Logistics\_Vision.pbix

├── screenshots/

└── README.md

```



\## ▶️ How to Use

1\. Download `Logistics\_Vision.pbix`.

2\. Open it with \*\*Power BI Desktop\*\*.

3\. Use the left menu to navigate between pages.



\## 👤 Author

\*\*Abdelwahab Abdallah Mansour\*\*

Junior Data Analyst | SQL · Power BI · Excel · Python



\[LinkedIn](https://linkedin.com/in/abdelwahab-abdallah) · \[Email](mailto:abdelwahababdallah2002@gmail.com)



> Note: the dataset is for portfolio/educational purposes.

