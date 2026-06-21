<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rounded&color=A100FF&height=200&section=header&text=Accenture%20India%20HR%20Analytics&fontSize=36&fontColor=FFFFFF&fontAlignY=38&desc=Power%20BI%20%7C%20People%20Analytics%20%7C%20Enterprise%20Workforce%20Intelligence&descAlignY=58&descFontSize=15&descFontColor=FFD700" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black"/>
  <img src="https://img.shields.io/badge/Domain-HR%20%26%20People%20Analytics-A100FF?style=for-the-badge&logo=accenture&logoColor=white"/>
  <img src="https://img.shields.io/badge/Dataset-1M%2B%20Records-28A745?style=for-the-badge&logo=databricks&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pages-5%20Dashboard%20Views-E91E63?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge"/>
</p>

---

## 👥 Project Overview

This project is a **5-page enterprise-scale Power BI HR analytics solution**, modeled on Accenture India's workforce structure across 15 departments, 12 cities, and 10 job levels. Built on a star-schema data model spanning **over 1 million records** across 6 fact tables, the dashboard delivers end-to-end people analytics — from workforce composition and attrition to compensation, performance, promotions, and an executive-level rollup.

> 💡 *Designed to simulate how a large IT/consulting firm's HR leadership would track headcount health, retention risk, pay equity, and talent development in a single connected report.*

---

## 🎥 Project Overview

🎬 Full walkthrough video → [Watch Accenture_India_HR_Analytics_Dashboard.mp4](#)

---

## 📸 Dashboard Preview

### 🧭 Page 1 — Workforce Overview
> *Total/active headcount, attrition rate, average tenure, gender mix, department distribution, and hiring trend*

![Workforce Overview Dashboard](Screenshots/Page1.png)

---

### 📉 Page 2 — Attrition & Retention Analysis
> *Attrition and retention rate, attrition by department/gender/location, and employee performance segmentation*

![Attrition & Retention Dashboard](Screenshots/Page2.png)

---

### 💰 Page 3 — Compensation & Salary Analytics
> *Total payroll, salary distribution by department/job role/location, and top 10 highest-paid employees*

![Compensation & Salary Analytics Dashboard](Screenshots/Page3.png)

---

### ⭐ Page 4 — Performance & Promotion Analytics
> *Performance rating distribution, promotion eligibility, high performers, and training completion analysis*

![Performance & Promotion Dashboard](Screenshots/Page4.png)

---

### 📋 Page 5 — Executive Summary
> *Employee experience distribution, department ranking, training category popularity, and recruitment source effectiveness*

![Executive Summary Dashboard](Screenshots/Page5.png)

---

### 🔗 Data Model
> *Star-schema model with 6 fact tables connected to 5 shared dimension tables*

![Data Model](Screenshots/ModelView.png)

---

## 🎯 Key Business KPIs

| Dashboard Page | KPI | Value |
|---|---|---|
| 🧭 Workforce Overview | Total Employees | 50,000 |
| 🧭 Workforce Overview | Active Employees | 48,006 |
| 🧭 Workforce Overview | Attrition Rate | **16.00%** |
| 🧭 Workforce Overview | Average Tenure | 2.50 years |
| 🧭 Workforce Overview | Male Employees | 30,388 (60.78%) |
| 📉 Attrition & Retention | Total Attritions | 8,000 |
| 📉 Attrition & Retention | Retention Rate | **84.00%** |
| 💰 Compensation | Total Payroll | ₹ 165.30 Billion |
| 💰 Compensation | Average Salary | ₹ 3.31 Million |
| 💰 Compensation | Highest Salary | ₹ 6.27 Million |
| 💰 Compensation | Median Salary | ₹ 3.30 Million |
| ⭐ Performance & Promotion | Average Rating | 3.58 / 5 |
| ⭐ Performance & Promotion | Promotion Eligible | 12,000 |
| ⭐ Performance & Promotion | High Performers | 45,000 |
| ⭐ Performance & Promotion | Training Completion % | 92.01% |

---

## 🗄️ Data Model — Star Schema

The model uses **5 shared dimension tables** connected to **6 independent fact tables**, all joined through `EmployeeID`, `DepartmentID`, `LocationID`, `JobLevelID`, and `DateKey`.

| Table | Type | Rows | Key Columns |
|---|---|---|---|
| `DimEmployee` | Dimension | 50,000 | EmployeeID, EmployeeName, Gender, DepartmentID, LocationID, JobLevelID |
| `DimDepartment` | Dimension | 15 | DepartmentID, DepartmentName |
| `DimJobLevel` | Dimension | 10 | JobLevelID, JobLevel |
| `DimLocation` | Dimension | 12 | LocationID, City |
| `DimDate` | Dimension | 1,461 | DateKey, Date, Year, Quarter, Month |
| `FactWorkforce` | Fact | 50,000 | EmployeeID, CurrentSalary, TenureYears, YearsExperience, IsActive |
| `FactAttrition` | Fact | 8,000 | EmployeeID, AttritionReason, DepartmentID, LocationID |
| `FactCompensation` | Fact | 50,000 | EmployeeID, BaseSalary, Bonus, VariablePay |
| `FactPerformance` | Fact | 150,000 | EmployeeID, PerformanceRating, PromotedFlag, HighPerformerFlag |
| `FactRecruitment` | Fact | 500,000 | CandidateID, EmployeeID, DateKey, Source, Stage |
| `FactTraining` | Fact | 250,000 | EmployeeID, CompletedFlag, CourseCategory |

### Departments Covered (15)
Technology · Consulting · Operations · Strategy · Finance · HR · Marketing · Data Science · Cloud · Cyber Security · SAP · AI & ML · Legal · Analytics · PMO

### Job Levels (10)
Intern → Analyst → Senior Analyst → Consultant → Senior Consultant → Manager → Senior Manager → Associate Director → Director → Partner

### Locations Covered (12)
Bengaluru · Hyderabad · Pune · Mumbai · Chennai · Gurugram · Noida · Kolkata · Ahmedabad · Jaipur · Kochi · Indore

---

## 🧩 Dashboard Navigation

The report uses a custom Accenture-branded left sidebar with five pages:

| Page | Focus Area |
|---|---|
| 📈 **Workforce Overview** | Headcount, attrition rate, tenure, gender mix, department/location distribution, hiring trend |
| 📊 **Attrition & Retention** | Attrition/retention rate, attrition by department, gender, location, performance segment |
| 💼 **Compensation Analytics** | Payroll, salary by department/job role/location, top paid employees |
| 🧩 **Performance & Promotion** | Rating distribution, promotion eligibility, high performers, training completion |
| 📋 **Executive Summary** | Experience distribution, department ranking, training popularity, recruitment source effectiveness |

Global filters available across pages: **Year, Quarter, Department, CourseCategory, City, JobLevel, Gender**.

---

## 🛠️ Technical Implementation

### ⚙️ Power Query Transformations
- Standardized data types across 5 dimension and 6 fact tables
- Built **CourseCategory** and **Stage** groupings for training and recruitment funnel analysis
- Derived **Salary Bands** (Low/Medium/High) and **Experience Bands** (0-2, 3-5, 6-10, 10+ years)
- Cleaned and mapped `DepartmentID`, `LocationID`, and `JobLevelID` foreign keys across all fact tables
- Aggregated multi-row `FactPerformance` and `FactTraining` records per employee for rating and completion analysis

### 🎨 Design Choices
- **Theme:** Accenture corporate purple (`#A100FF`) on dark navy sidebar, white canvas
- **Branding:** Official Accenture logo and wordmark in the top-left header
- **Navigation:** Custom icon-based left sidebar across all 5 pages
- **Visuals:** KPI cards, donut charts, horizontal bar charts, icicle/segment charts, ranked tables, geographic bubble maps
- **Filters:** Year, Quarter, Department, CourseCategory, City, JobLevel, and Gender slicers synced across relevant pages

---

## 💡 Key Insights Uncovered

### Workforce Overview
- 🏢 Headcount is evenly spread across all 15 departments, ranging narrowly from **3.2K to 3.5K** employees each — no single department dominates
- ⚖️ Gender split stands at **60.78% male / 39.22% female**
- 📉 Hiring trend shows a **decline starting in 2024**, dropping from a peak of 125,259 to 124,417 by 2025

### Attrition & Retention
- 🔴 Overall attrition sits at **16%**, with **84% retention** — a healthy benchmark for a large-scale workforce
- 👩 Attrition skews slightly more male-driven, with **60.19% of attritions from male employees**
- 📊 The **largest segment of attrited employees ("Exceeds Expectations")** totals 60,339 — suggesting top performers are also leaving, a key retention risk signal

### Compensation & Salary
- 💰 Total payroll stands at **₹165.30 Billion** across 50,000 employees, with a tight average-to-median salary gap (₹3.31M vs ₹3.30M), indicating low pay skew
- 🏆 The highest individual salary recorded is **₹6.27 Million**
- 📈 The **"Medium" salary band holds the largest share (42.68%)** of the workforce

### Performance & Promotion
- ⭐ Average performance rating across the org is **3.58 / 5**
- 🚀 **45,000 employees (90%)** are flagged as high performers, with **12,000 promotion-eligible**
- 🎓 Training completion rate stands strong at **92.01%**

### Executive Summary
- 🏅 **SAP** leads department ranking with 3,477 points, closely followed by PMO and Data Science
- 📚 **Data Science** is the most popular training category at 27.0K completions
- 📣 **Referral and LinkedIn** are the top two recruitment sources, each contributing ~16.8% of total candidates — recruitment sourcing is highly balanced across all 6 channels

---

## 🚀 How to Use

1. **Clone this repository**
   ```bash
   git clone https://github.com/HarshalVora86/Accenture_India_HR_Analytics_Dashboard.git
   ```

2. **Open the Power BI file**
   - Launch **Power BI Desktop** (free download from Microsoft)
   - Open `Accenture_India_HR_Analytics_Dashboard.pbix`

3. **Reconnect data sources** *(if prompted)*
   - Point to the `/data/` folder containing all CSV files
   - Refresh the data model

4. **Explore the 5 dashboard pages** using the left navigation panel

---

## 🧰 Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/Power%20BI%20Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black" height="28"/>
  &nbsp;
  <img src="https://img.shields.io/badge/DAX-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" height="28"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Power%20Query%20(M)-217346?style=flat-square&logo=microsoft&logoColor=white" height="28"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Data%20Modeling-28A745?style=flat-square&logo=databricks&logoColor=white" height="28"/>
  &nbsp;
  <img src="https://img.shields.io/badge/Bing%20Maps-0078D4?style=flat-square&logo=bingmaps&logoColor=white" height="28"/>
</p>

---

## 👨‍💻 About the Author

**Harshal Vora**
*Data Analytics Enthusiast | Power BI | MySQL | Excel | Python*


<p>
  <a href="https://github.com/HarshalVora86">
    <img src="https://img.shields.io/badge/GitHub-HarshalVora86-181717?style=for-the-badge&logo=github"/>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/harshal-vora-344601251/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin"/>
  </a>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rounded&color=A100FF&height=100&section=footer&fontColor=white"/>
</p>
