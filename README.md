# Swimmers Club Database

A 24-table relational database designed for a hypothetical swim club, covering members, events, facility operations and suppliers. Built as a team project for [Course Name, e.g., Database Management Systems] at the University at Buffalo.

**Team:** Built by a team of 4. We worked together on every stage: requirements, schema design, the ERD and the SQL queries.

---

## Entity-Relationship Diagram

![Swimmers Club ERD](https://drive.google.com/file/d/1K8AvBWD3H2eabeeSss3Vm_1bSAT9DwYu/view?usp=sharing)

---

## What the Database Covers

- **Members & swimmers:** [swimmer profiles, age groups, enrollment]
- **Events & participation:** [competitions, courses, entries]
- **Staff:** [coaches, maintenance, schedules]
- **Facility operations:** [pools, maintenance]
- **Purchasing:** [suppliers, orders, bills, products]

---

## Design Highlights

- **Normalized to 3NF** to reduce redundancy and keep updates consistent
- **Primary and foreign keys** enforce relationships between members, events, staff and suppliers
- **Associative Entities** handle many-to-many relationships, such as swimmers ↔ events
- **Constraints** such as [CHECK, NOT NULL, UNIQUE] protect data quality

---

## Example Queries

### 1. How much total money has the facility spent with each supplier across all paid bills?

```sql
SELECT 
  s.Supplier_Name, 
  s.Supplier_Specialty, 
  COUNT(b.Bill_Number) AS Total_Bills, 
  SUM(b.Bill_Amount) AS Total_Spent
FROM SUPPLIER s
JOIN BILL b ON s.Supplier_Name = b.Supplier_Name
GROUP BY 
  s.Supplier_Name, 
  s.Supplier_Specialty 
  ORDER BY Total_Spent DESC;
```

**Result (sample):**

| Supplier      | Supplier_Specialty | Total_Bills | Total_Spent |
|---------------|--------------------|-------------|-------------|
| Fantastic.    | Repair Kits,       | 2           | 4000        |
| Everything Co.| Cleaning Supplies  |             |             |

Calculates the total dollar amount spent (Total_Spent) and number of bills (Total_Bills) for each vendor, ranked from the highest-spend supplier to the lowest.
Helps facility management identify top-spend vendors so they can negotiate bulk discounts or review recurring supply expenses.

---

### 2. Which competitions interest our swimmers the most?

```sql
SELECT
    c.Competition_Name,
    c.Competition_Award,
    COUNT(ce.Swimmer_ID) AS Total_Entries
FROM COMPETITION c
LEFT JOIN COMPETITION_ENTRIES ce
    ON c.Competition_Name = ce.Competition_Name
GROUP BY
    c.Competition_Name,
    c.Competition_Award
ORDER BY Total_Entries DESC
```

**Result (sample):**

| Competition_Name | Competition_Award | Total_Entries |
|------------------|-------------------|---------------|
| Regional 1       | 100               |  40           |   

**What it shows:** The Regional 1 competition holds the most amount of swimmers with 40, and an award amount of $100

---


## Tools

SQL · Oracle Apex · draw.io · Relational Design

---
