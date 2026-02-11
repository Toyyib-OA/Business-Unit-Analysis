# Business-Unit-Analysis
Business Unit is a department, this analysis was done to help HR and company understand its impact and effects on overall output using Power BI
<img width="1337" height="745" alt="image" src="https://github.com/user-attachments/assets/39916e03-2091-4d09-83a6-df198dba431d" />

# Business Unit Analysis

## 1. Introduction

This analysis uses the business unit as the main focus. We've broken things down by unit to help each team member explore their assigned metrics—like termination types, performance, or gender—with more clarity. The idea is to understand how different units are doing and where support or action might be needed.

### 1.2 Objectives

- To break down key workforce metrics by business unit for better visibility.
- To identify patterns in areas like termination, performance, and compensation.
- To support focused team discussions and recommendations based on unit-specific insights.
- To uncover which units may need extra attention, support, or recognition.

### 1.3 Scope

This analysis looks at both current and exited employees across all business units. It focuses on key areas like termination types, performance, demography, and employee classification. Everything is viewed through the business unit to help us see what’s really happening in each one.

### 1.4 Data Set Overview

- **Data Source:** The data is sourced from a reliable channel.  
- **Initial Dataset Review:** The dataset contains 3,000 rows and 26 columns.

### 1.5 Key Columns

1. **Emp ID:** A unique number or code assigned to each employee within an organization.
2. **Business Unit:** A distinct part of a company that operates with a degree of independence.
3. **Employee Rating:** A score that shows how well an employee is performing based on evaluations or reviews.
4. **Employee Type:** The kind of work arrangement in contract signed — full-time, part-time, or contract.
5. **Performance Score:** A number or grade reflecting overall job performance over a period.
6. **Gender Code:** A code used to identify a person’s gender (e.g., Male, Female).
7. **Pay Zone:** A salary range or level assigned to a job based on responsibilities and market value.
8. **Employee Classification Type:** How a business categorizes its workers for legal and operational purposes.
9. **Termination Type:** The manner in which an employment relationship ends.
10. **Department Type:** A distinct area responsible for specific functions or tasks.
11. **Date of Birth:** The specific date (day, month, year) when a person was born.
12. **State:** A political unit with sovereignty over a defined territory.
13. **Job Function Description:** Outline of core tasks, duties, and responsibilities of a position.
14. **Race Desc:** A category describing a group of people who share physical characteristics.

---

## 2. Exploratory Data Analysis (EDA)

The dataset contains information on 3,000 employees across 10 business units:

- **Gender Distribution:** 1,318 males (44%) and 1,682 females (56%).
- **Racial Categories:** 5 categories.
- **Average Performance Rating:** 2.96.

### Key Breakdowns

- **Gender Distribution by Business Unit:**
- <img width="875" height="260" alt="image" src="https://github.com/user-attachments/assets/f77d8bd5-4ebd-4799-a373-0c2ebed8b31a" />

  Relatively balanced spread, with slight female dominance in most units.

- **Pay Zone vs Performance Score:**
- <img width="958" height="393" alt="image" src="https://github.com/user-attachments/assets/926e7b77-b957-4acc-bfcd-17947fe1ae93" />

  Most employees fall into **Zone A** and **Zone B**, with the majority rated as *"Fully Meeting Expectations."*

- **Employee Type Distribution:**
- <img width="978" height="451" alt="image" src="https://github.com/user-attachments/assets/e24429b6-3517-4893-8d03-917aac454ee5" />

  Majority are **full-time**, followed by **contract** and **part-time** staff.

- **Performance Score by Business Unit:**
- <img width="950" height="426" alt="image" src="https://github.com/user-attachments/assets/5b2b6b79-a402-41a1-9e19-483baae0f8d0" />
 
  Some units show higher numbers in *"Needs Improvement"* or *"PIP"* categories.

- **Termination Types:**
- <img width="904" height="318" alt="image" src="https://github.com/user-attachments/assets/28c0b468-e957-4659-82b9-b37c11c9c61c" />

  Heavily skewed toward **"Unknown"**, followed by nearly equal proportions of:
  - Involuntary  
  - Voluntary  
  - Resignation  
  - Retirement  

- **Employee Ratings by Business Unit:**
- <img width="912" height="410" alt="image" src="https://github.com/user-attachments/assets/0dc7c787-f4e6-43e4-90c4-16758649d704" />

  The **PL** unit has the highest average rating (**3.06**).

This EDA identifies patterns in employee demographics, performance, and classification, setting the stage for deeper business unit analysis.

---

## 3. Key Insights

### Gender Balance Leans Female
Females make up 56% of the workforce, compared to 44% males. This trend is consistent across most business units.

### Performance Concentrated in “Fully Meets”
Most employees across Pay Zones and Business Units fall under *“Fully Meets Expectations”*, indicating overall stable performance.

### PL Unit Leads in Average Performance
The **PL business unit** has the highest average rating at **3.06**, slightly above the overall average of 2.96.

### Termination Data Lacks Clarity
A large portion of terminations is tagged as **“Unknown”**, limiting detailed analysis.

### Most Employees are Full-Time
Full-time employment dominates across all business units.

### Zone A Holds More High Performers
- Zone A: 133 employees exceeding expectations  
- Zone B: 123 employees exceeding expectations  

This may suggest stronger performance concentration at higher salary levels.

### BPC and EW Units Need Attention
These units show relatively higher counts in:
- “Needs Improvement”
- “PIP” categories

---

## 4. Recommendations

### 1. Strengthen Feedback and Goal-Setting
Provide clearer performance feedback and structured goal-setting to encourage higher achievement.

### 2. Learn from High-Performing Units
Study best practices from top-performing units like **PL** and replicate successful strategies.

### 3. Support Lower-Performing Units
Provide coaching, improved tools, and workload adjustments for **BPC** and **EW**.

### 4. Balance Performance Across Pay Zones
If Zone A’s stronger performance is linked to pay or support systems, apply similar strategies to Zone B.

### 5. Prioritize Oversight in Larger Units
Maintain closer oversight of larger units like **PL, BPC, and NEL**, as small issues can have large-scale impact.
