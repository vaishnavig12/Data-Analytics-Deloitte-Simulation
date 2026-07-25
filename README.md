# Deloitte Data Analytics Virtual Experience Program

## 📌 Project Overview
This repository contains my work from the **Deloitte Data Analytics Virtual Experience Program** on Forage. The program consisted of two tasks focused on real-world data analytics problems for Daikibo Industrials.

---

## 📊 Task 1: Data Analysis (Tableau Dashboard)

### Problem Statement
Daikibo, a manufacturing company with 4 factories, collected telemetry data from its machines for one month (May 2021). They wanted to answer:
1. **In which location did machines break the most?**
2. **Which machines broke most often in that location?**

### Solution
- Built an interactive **Tableau dashboard** to analyze downtime across factories
- Created a calculated field `Unhealthy` to quantify downtime (10 mins per unhealthy status)
- Implemented **filter actions** to dynamically explore factory-specific device breakdowns

### Dashboard Preview

![Dashboard - All Factories](Tableau-Dashboard/Dashboard_Screenshot.png)
*Top: Down Time per Factory | Bottom: Down Time per Device Type*

![Dashboard - Filtered View](Tableau-Dashboard/daikibo-factory-seiko.png)
*Filtered view showing Seiko factory's device breakdown*

### Key Findings
- **Daikibo Factory Seiko** had the highest downtime (480 mins)
- **LaserWelder** was the most frequently broken device at Seiko

---

## ⚖️ Task 2: Forensic Technology (Excel Classification)

### Problem Statement
Deloitte's Forensic Tech team analyzed employee compensation data and generated an equality score for each job role. The task was to classify these scores.

### Classification Rules

| Score Range | Classification |
|-------------|----------------|
| -10 to +10 | Fair |
| -19 to -11 OR 11 to 19 | Unfair |
| ≤ -20 OR ≥ 20 | Highly Discriminative |

### Solution
- Added a 4th column `Equality Class` using Excel formula:
```excel
=IF(AND(C2>=-10, C2<=10), "Fair", IF(OR(C2<=-20, C2>=20), "Highly Discriminative", "Unfair"))
```

### Sample Output

| Factory | Job Role | Equality Score | Equality Class |
|---------|----------|---------------|----------------|
| Daikibo Factory Meiyo | C-Level | -25 | Highly Discriminative |
| Daikibo Factory Meiyo | Director | -19 | Unfair |
| Daikibo Factory Meiyo | Engineer | -8 | Fair |
| Daikibo Factory Seiko | VP | -19 | Unfair |
| Daikibo Berlin | Operational Support | 0 | Fair |

[View Full Excel File](Excel-Classification/Equality_Table_Final.xlsx)

---

## 🛠️ Tools Used
- **Tableau** – Data visualization and dashboard creation
- **Microsoft Excel** – Data classification and formula implementation
- **JSON** – Data source format

---

## 📜 Certificate

![Certificate](Certificate/completion_certificate_page-0001.jpg)

---

## 📌 Key Learnings
- Translating business questions into data-driven visualizations
- Using calculated fields and filter actions in Tableau
- Implementing nested conditional logic in Excel
- Classifying data based on defined business rules

---

## 🔗 Connect with Me
- **LinkedIn:** [linkedin.com/in/vaishnavi-garule](https://linkedin.com/in/vaishnavi-garule)
- **Email:** [your-email@gmail.com](mailto:your-email@gmail.com)

---

⭐ If you found this useful, consider giving this repo a star!
