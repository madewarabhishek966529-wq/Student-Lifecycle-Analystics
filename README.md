# 🎓 Student Lifecycle Analytics Dashboard

**An end-to-end business intelligence solution that tracks the student journey from first inquiry to alumni onboarding.**

Built with **Google Data Studio** and **Microsoft Excel / Google Sheets**.

[![Live Dashboard](https://img.shields.io/badge/Data%20Studio-View%20Live%20Dashboard-4285F4?style=for-the-badge&logo=googleanalytics&logoColor=white)](https://datastudio.google.com/s/klpAeFMvQks)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-Data%20Modeling-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

🔗 **[Explore the live dashboard](https://datastudio.google.com/s/klpAeFMvQks)**

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Objectives](#-objectives)
- [At a Glance](#-at-a-glance)
- [Dashboard Pages](#-dashboard-pages)
- [Financial Insights](#-financial-insights)
- [Data Architecture](#-data-architecture)
- [Calculated Fields](#-calculated-fields)

---

## 📌 Overview

Educational institutions often hold admissions, academic, finance and placement data in separate silos, which makes it hard to see a student's journey as a whole.

This project brings **7 linked datasets** into a single 7-page executive dashboard, covering **250 student inquiries** (`STU-2026001` to `STU-2026250`) across 5 programs:

- B.Tech Computer Science
- B.Tech Data Science
- B.Tech Electronics
- BCA
- MBA Analytics

---

## 🎯 Objectives

| Area | Objective |
| :--- | :--- |
| **Admissions** | Track the funnel from inquiry to admission to enrollment |
| **Retention** | Flag at-risk students early using a `< 75%` attendance threshold |
| **Finance** | Reconcile tuition, hostel fees, scholarships, pending dues and refunds |
| **Outcomes** | Evaluate placements, recruiters, salary packages (LPA) and alumni onboarding |

---

## ⚡ At a Glance

| Inquiries | Admission Records | Enrolled | Placement & Alumni Records | Subject Records |
| :---: | :---: | :---: | :---: | :---: |
| **250** | **227** | **190** | **91** | **4,052** |

---

## 📊 Dashboard Pages

| # | Page | What It Shows |
| :---: | :--- | :--- |
| 1 | **Executive Overview** | Headline KPIs for admissions, active students, finance and placements |
| 2 | **Admissions & Campus Services** | Conversion funnel, scholarship distribution, hostel and transport opt-ins, LMS onboarding, custom filters |
| 3 | **Academic Performance & Retention** | Attendance vs. CGPA scatter plot, active backlogs, retention risk segments |
| 4 | **Semester & Subject Drill-Down** | Program comparisons, grade distribution (`O` to `C`), Semester 1–8 trends, conditionally formatted transcripts |
| 5 | **Finance & Revenue Bridge** | Fee composition and a collection vs. pending/refund waterfall |
| 6 | **Placement & Alumni Tracking** | Placement rate, top recruiters, job roles, package comparison, degree and no-dues status |
| 7 | **[Page 7 name]** | [What this page shows] |

---

## 💰 Financial Insights

*Based on 190 invoices.*

| Metric | Amount | Notes |
| :--- | ---: | :--- |
| **Net Payable** | ₹2.91 Cr | ₹2.57 Cr tuition + ₹55.25 L hostel − ₹22.10 L scholarships (8.6% of tuition) |
| **Total Collected** | ₹2.62 Cr | **90.1%** overall; **95.8%** for active and graduated students |
| **Balance Due** | ₹28.88 L | 9.9% of net payable |

**Balance breakdown**

| Category | Amount | Invoices | Detail |
| :--- | ---: | :---: | :--- |
| Pending dues | ₹10.88 L | 25 | 8 active, 17 graduated |
| Withdrawn / refund cases | ₹18.00 L | 19 | ₹10.77 L already paid by these students is awaiting review |

---

## 📂 Data Architecture

| File | Stage | Records | Key Fields |
| :--- | :--- | :---: | :--- |
| `1_student_inquiries.xlsx` | Inquiry | 250 | `Student_ID`, inquiry source, program interest |
| `2_student_admissions.xlsx` | Admission | 227 | Admission status, scholarship eligibility, test scores |
| `3_student_enrollment.xlsx` | Enrollment | 190 | Enrollment date, program, section, hostel, transport, library ID, LMS activation, orientation |
| `4_student_academics.xlsx` | Academics | 190 | Semester, attendance %, LMS logins, assignment submission %, CGPA, backlogs, retention risk, status |
| `5_student_finance.xlsx` | Finance | 190 | Tuition, hostel, scholarships, net payable, collections, pending dues, refund status |
| `6_student_placement_alumni.xlsx` | Placement & Alumni | 91 | `Placement_Status`, `Recruiter_Company`, `Job_Role`, `Package_LPA`, `No_Dues_Cleared`, `Degree_Issued`, `Alumni_Portal_Joined` |
| `7_student_semester_subject_records.xlsx` | Semester & Subjects | 4,052 | `Record_ID`, `Semester`, `Subject_Code`, `Subject_Name`, `Credits`, `Classes_Held`, `Classes_Attended`, `Attendance_Pct`, `Internal_Marks_30`, `External_Marks_70`, `Total_Marks_100`, `Grade`, `Grade_Point`, `Result_Status` |

📘 **Combined workbook:** `student_lifecycle_dataset_v2.xlsx`

---

## 🧮 Calculated Fields

**Weighted GPA Proxy**: average grade point, weighted by subject credits.

```sql
SUM(Credits * Grade_Point) / SUM(Credits)
```
