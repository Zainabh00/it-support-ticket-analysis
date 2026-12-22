# 🎫 IT Support Ticket Analysis

A Power BI dashboard that analyzes IT support tickets to show where requests come from, how fast they are solved, and how delays affect user satisfaction.

> **Note:** The data is synthetic (randomly generated) for a portfolio project. It does not describe any real organization, person, or ticket.

---

## 📊 Dashboard Preview

![Dashboard](dashboard.png)

---

## 📌 Business Questions

1. How many tickets were raised, and how many are still unresolved?
2. Which issue categories cause the most tickets?
3. How long does each category take to resolve?
4. What share of resolved tickets met the SLA target for their priority?
5. How does ticket volume change by month?
6. Are late tickets rated lower by users?

---

## 🗂️ Data

| Table | Description |
|---|---|
| `Tickets` | 500 tickets (Jan to Nov 2026): category, issue, priority, status, department, channel, technician, created and resolved time, satisfaction rating |
| `SLA Targets` | Target resolution hours by priority (Critical 4h, High 8h, Medium 24h, Low 72h) |

The two tables are related on `Priority`.

---

## ✨ What I Did

- Built a data model linking tickets to SLA targets
- Created calculated columns for resolution hours and on-time status using `RELATED`
- Wrote DAX measures: Total Tickets, Unresolved Tickets, Avg Resolution Hours, % Within Target, Avg Satisfaction
- Designed a one-page dashboard with KPI cards, five charts, and slicers for department and technician

---

## 📊 Key Findings

| Metric | Result |
|---|---|
| Total tickets | 500 |
| Resolved within target | 82.6% |
| Average resolution time | 12.7 hours |

- **Printer** and **account & password** issues are the most frequent, but they are solved fastest.
- **Hardware** issues take about **31 hours** on average, the longest of any category.
- Only **40%** of **critical** tickets met their target, the lowest of any priority.
- Late tickets were rated **3.07 / 5**, compared with **4.21** for on-time tickets.

**Recommendation:** Keep common spare parts on hand for hardware faults, and give critical tickets a dedicated fast-track queue.

---

## 🛠️ Tools

Power BI · DAX · Excel · Data Modeling

---

## 📁 Files

| File | Description |
|---|---|
| `IT_Support_Dashboard.pbix` | Power BI dashboard |
| `IT_Support_Tickets.xlsx` | Dataset, SLA targets, dashboard questions, and expected answers |
| `dashboard.png` | Dashboard screenshot |

---

👩‍💻 **Zainab Al Obaid** · [LinkedIn](https://www.linkedin.com/in/zainab-al-obaid) · [Portfolio](https://zainabh00.github.io/portfolio/)
