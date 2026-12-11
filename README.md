# 📊 HR Analytics Dashboard (Power BI)

## 📌 Project Overview

This project is an interactive **Power BI Dashboard** designed to analyze workforce demographics, employee attrition, compensation trends, and tenure metrics across an organization of **1,470 employees**. By transforming raw HR data into actionable visual insights, this dashboard helps HR teams and leadership identify key drivers of turnover and make data-driven retention decisions.

## 🎯 Key Metrics & KPIs Tracked

* **Total Employees:** `1.47K` (1,470 employees)

* **Average Tenure:** `7.01 years`

* **Average Monthly Income:** `$6.50K`

* **Attrition Rate & Attrition Count:** Tracks overall employee turnover across the organization.

## 🎛️ Interactive Filters (Slicers)

Users can dynamically slice and filter the entire dashboard using four top-level slicers:

* **Department** (Research & Development, Sales, Human Resources)

* **Age Group**

* **Job Role**

* **Tenure Group**

## 📈 Dashboard Visuals & Breakdown

1. **Attrition Count by Job Role (Horizontal Bar Chart):** Compares headcount/attrition across all 9 job roles—highlighting the highest volume in *Sales Executive*, *Research Scientist*, and *Laboratory Technician*.

2. **Attrition Rate by OverTime (Donut Chart):** Visualizes the split between employees working overtime (`28.3%`) vs. non-overtime (`71.7%`).

3. **Average Monthly Income by Job Level (Column Chart):** Shows clear salary progression across Job Levels 1 through 5, scaling from ~$2.8K at Level 1 to ~$19K+ at Level 5.

4. **Attrition & Employee Count by Department (Clustered Column Chart):** Breaks down workforce distribution across *Research & Development*, *Sales*, and *Human Resources*.

## 📸 Dashboard Preview

![HR Analytics Dashboard Preview](assets/dashboard_preview.png)

> *Note: Upload your dashboard screenshot to an `assets/` folder in this repository and name it `dashboard_preview.png` (or update the image path above) so it renders automatically on GitHub.*

## 💡 Key Insights

* **Department Distribution:** *Research & Development* makes up the largest share of the workforce (~960 employees), followed by *Sales* (~450) and *Human Resources* (~63).

* **Role Concentration:** *Sales Executives*, *Research Scientists*, and *Laboratory Technicians* represent the top three roles by volume and require focused retention strategies.

* **Compensation Scaling:** Average monthly income increases steadily with seniority across Job Levels 1 to 5, with a noticeable jump between Level 3 and Level 4.

* **Overtime Impact:** Nearly `28.3%` of the workforce works overtime, making workload management a key area to monitor for burnout and turnover.

## 🛠️ Tools & Technologies Used

* **Microsoft Power BI Desktop** – Data modeling, DAX calculations, and interactive visualizations.

* **Power Query** – Data cleaning, transformation, and shaping.

* **DAX (Data Analysis Expressions)** – Custom measures for averages, counts, and attrition metrics.

* **Custom Icons & Theme** – Cohesive purple Fluent-style color palette and KPI card icons for clear visual hierarchy.

## 🚀 How to Use This Project

1. **Clone the repository:**

   ```bash
   git clone https://github.com/pinky1202/your-repo-name.git
   ```

2. **Open the report:**

   * Ensure you have [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.

   * Open `HR Analytics Dashboard  project.pbix` from this repository.

3. **Explore:**

   * Use the top slicers (*Department*, *Age Group*, *JobRole*, *Tenure Group*) and click on any visual to cross-filter the data.

## 📂 Repository Structure

```text
├── HR Analytics Dashboard  project.pbix   # Main Power BI report file
├── assets/                                # Dashboard screenshots
│   └── dashboard_preview.png
└── README.md                              # Project documentation
```

## 📬 Contact

Created by **Pinky** – feel free to connect on [GitHub](https://github.com/pinky1202) and [LinkedIn](https://www.linkedin.com/in/pinky-undefined-792a39444/).
