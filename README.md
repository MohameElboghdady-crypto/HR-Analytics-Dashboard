# HR-Analytics-Dashboard



## 📌 Project Overview
This dashboard gives HR a clear view of workforce size, attrition, and payroll costs across branches, nationalities, and job titles.


##  🔗 Goal:
Build an interactive HR dashboard that tracks headcount, attrition, and salary costs across branches and companies, so HR and management can spot turnover risks and control compensation costs.

##  🔗 Data:
Records of 2,076 employees spanning 1989 to 2022 (branch, company, job title, nationality, gender, employment status, and salary components), modeled with a custom date table in a star schema.

##  🔗 What I did:
- **Built a 2-page report: an Overview (workforce and attrition) and a Salary Dashboard**
- **Wrote DAX measures for Active Employees, Left Employees, Attrition Rate %, Total Cost, Average Salary, and Median Salary per Branch.**
- **Tracked active vs. left employees over 30+ years with an area chart, and compared attrition rate across branches.**
- **Analyzed workforce composition by gender, nationality, and job title**
- **Broke down the salary package into basic salary and allowances (housing, food, medical, transportation, travel) and compared pay across branches.**
- **Added slicers (branch, company, gender, nationality, employment status), a metric-switch parameter, and page navigation.**
- **Add a calculated column that compares each employee’s salary to their department’s median (𝑆𝑎𝑙𝑎𝑟𝑦 𝑃𝑒𝑛𝑒𝑡𝑟𝑎𝑡𝑖𝑜𝑛 𝑅𝑎𝑡𝑖𝑜)**
- 
##  🚀 Key finding:
-**Attrition is concentrated in a few branches, led by Fleet Warehouse.**
   The overall attrition rate is 8.57% (178 employees left out of about 2K), but Fleet Warehouse reaches 16.67%, almost double the company average, followed by Civil Projects at 9.93%. Nitaqat has the lowest rate at 1.42%. Retention efforts should start with these two branches.

 **Pay varies widely across branches, and the highest-attrition branch is among the lowest paid.**
   Average salary ranges from $9.7K at Alumco Projects to $2.5K at Fleet Warehouse, nearly 4x higher. Fleet Warehouse has both the lowest average salary and the highest attrition, so compensation is worth investigating as a possible driver of turnover.

 ## 🚀 Visuals
 <img width="899" height="499" alt="image" src="https://github.com/user-attachments/assets/8890e214-5909-4b8c-879c-731eb4716c1c" />
 <img width="890" height="502" alt="image" src="https://github.com/user-attachments/assets/ca8434c2-0f39-45d9-a1e0-1bb14b01df69" />
 <img width="890" height="498" alt="image" src="https://github.com/user-attachments/assets/b964bbdf-1f98-4c3c-8283-395112942691" />


 ## 🛠️ Technologies Used
- **Power BI** for data visualization
- **Excel/CSV** for data preprocessing
-  **DAX** for making measurs

## 👤 About Me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue)](https://www.linkedin.com/in/mohamed-elboghdaddy-2536b1440/)
👋 Hi, I'm **Mohamed El-Boghdady**, a data analyst passionate about uncovering insights through data visualization. Connect with me on **LinkedIn**!

