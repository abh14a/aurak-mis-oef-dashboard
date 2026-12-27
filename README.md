# Higher Education MIS Architecture & OEF Presidential Power BI Dashboard

[![Power BI](https://img.shields.io/badge/Power%20BI-7%20Pages%20%7C%2018%20Tables-F2C811?logo=powerbi&logoColor=black)]()
[![DAX](https://img.shields.io/badge/DAX%20Measures-41%20Visualized-1B365D)]()
[![Framework](https://img.shields.io/badge/Framework-UAE%20OEF%20(6%20Pillars)-0D9488)]()
[![Architecture](https://img.shields.io/badge/Stack-PeopleSoft%20%2B%20Salesforce%20%2B%20BI-2B7A9E)]()

An enterprise digital transformation blueprint and interactive **Presidential Power BI Dashboard** designed for the **American University of Ras Al Khaimah (AURAK)**, integrating **Oracle PeopleSoft Campus Solutions (ERP)**, **Salesforce Education Cloud (CRM)**, and a centralized ETL/governance layer aligned with the **UAE Ministry of Education's Outcomes Evaluation Framework (OEF)**.

> **Data Notice:** This repository is a **portfolio case study**. Any data inside `AURAK_OEF_Presidential_Dashboard.pbix` are illustrative demonstration records created for dashboard prototyping—not confidential or internal university records.

---

## Enterprise MIS Architecture Blueprint

![MIS Architecture Blueprint](assets/aurak_mis_architecture.png)

The proposed architecture resolves fragmented, manual reporting across siloed university platforms by unifying:
* **Oracle PeopleSoft Campus Solutions (ERP / SIS):** Student lifecycle, academic records, HR, finance, budgeting, and research administration.
* **Salesforce Education Cloud (CRM):** Prospective student recruitment, employer/industry partnerships, MOUs, alumni relations, and community outreach.
* **ETL & Governance Layer:** API/batch synchronization, schema standardization, deduplication, university-wide data dictionary, RBAC, and annual OEF KPI review cycles.
* **Power BI Presentation Layer:** An executive **7-page dashboard** built on an **18-table relational model** and **41 visualized DAX measures**.

---

## Data Flow Mapping (Admissions & Supporting Pipelines)

![Admissions & Data Flow Mapping](assets/aurak_admissions_data_flow.png)

Five structured pipelines connect operational systems to real-time KPI monitoring:
1. **Admissions Flow (4.1):** Prospective leads captured in Salesforce CRM → accepted applicants transferred via ETL/API to PeopleSoft ERP → official SIS record & OEF tracking.
2. **Academic Records Flow (4.2):** Grades, attendance, schedules, and CGPA synced for Learning Outcomes analytics and curated advising insights.
3. **Employer & Internship Flow (4.3):** CRM employer profiles & MOUs linked with ERP placement records.
4. **Research Data Flow (4.4):** Grants, projects, and Scopus-indexed outputs fed to Research Outcomes KPIs.
5. **Community Engagement Flow (4.5):** Event participation and volunteer hours aggregated for Community Engagement tracking.

---

## Power BI Dashboard Overview (`AURAK_OEF_Presidential_Dashboard.pbix`)

| # | Dashboard Page | Key KPIs & Visuals | Cross-Filters (Slicers) |
| :---: | :--- | :--- | :--- |
| 1 | **Dashboard Home** | Navigation hub with 6 interactive pillar action buttons & descriptions | — |
| 2 | **Employment Outcomes** | Employment Rate, In-Field Rate, Internship Participation, Avg. Salary, Employer Satisfaction, Time-to-Employment line chart, OEF Risk cards | Faculty |
| 3 | **Learning Outcomes** | Graduation Rate, Retention Rate, Course Pass Rate, Avg. CGPA, Grade Distribution column chart, Enrollment Trend line chart, OEF Risk cards | Faculty, Department, Program, Enrollment Year |
| 4 | **Industry Collaboration** | Active MOUs, Total Internships, Completed Projects, Active Employers, Employer Satisfaction, Top Employers clustered column chart | Faculty, Department, Year, Employer |
| 5 | **Research Outcomes** | Total Publications, Scopus Publications, Research Grants, Avg. Citations, Research Output Trend line chart, Grant Sponsors bar chart | Faculty, Year, Sponsor |
| 6 | **Institutional Reputation** | International Students %, Nationalities, Media Mentions, Student–Faculty Ratio, Media Trend line chart, Azure Map nationality distribution | Faculty, Nationality, Media Source, Year |
| 7 | **Community Engagement** | Total Events, Volunteer Hours, Engaged Students, Avg. Hours/Student, Events by Faculty bar chart, Event Types pie chart | Faculty, Event Type, Year |

### OEF Risk Matrix Layer
Every pillar tracks institutional performance against three OEF risk lenses:
* **Performance Risk:** Core KPI drops below institutional target (e.g., Employment Rate < 65%).
* **Contextual Risk:** External or sector-level pressures (e.g., regional downturn in specific job markets).
* **Trigger Risk:** Sudden anomalies requiring rapid leadership intervention (e.g., abrupt retention drop).

---

## Relational Data Model (18 Tables)

* **Academic & Organizational (6):** `Faculties`, `Departments`, `Programs`, `Courses`, `Students`, `CourseEnrollments`
* **Employment & Industry (6):** `Employers`, `Internships`, `EmploymentRecords`, `MOUs`, `EmployerFeedback`, `IndustryProjects`
* **Research & Faculty (3):** `FacultyStaff`, `Publications`, `ResearchGrants`
* **Reputation & Outreach (3):** `MediaMentions`, `CommunityEvents`, `VolunteerHours`

---

## Repository Structure

```text
aurak-mis-oef-dashboard/
├── README.md
├── AURAK_OEF_Presidential_Dashboard.pbix          # 7-page Power BI prototype (18 tables, 41 visualized measures)
├── AURAK_Digital_Strategy_MIS_Architecture_Report.pdf  # Full consulting report (export from .docx)
└── assets/
    ├── aurak_mis_architecture.png                 # Figure 1: Enterprise ERP–CRM–BI blueprint
    ├── aurak_admissions_data_flow.png             # Figure 2: End-to-end Admissions & data pipelines
    └── dashboard_screenshots/                     # Optional: add PNG screenshots of all 7 Power BI pages
```

---

## Planned Polish / Known Prototype Refinements

* Export PNG screenshots of all 7 Power BI pages (since GitHub cannot render `.pbix` interactively in the browser).
* Fix one measure-name typo (`Average Employer Satsifaction` → `Satisfaction`) and organize all measures into a dedicated `_Measures` table.
* Add distinct `Trigger Risk` measures on the *Industry Collaboration*, *Research Outcomes*, *Institutional Reputation*, and *Community Engagement* pages (currently reusing Performance Risk cards on those pages).

---

## Project Team & Credits

Collaborative consulting report and dashboard prototype by:
* **Abdulla Alshehhi** — Business Analytics (BSBA) · GitHub: [@abh14a](https://github.com/abh14a)
* **Omar Mohammed**
* **Reem Hassan**
