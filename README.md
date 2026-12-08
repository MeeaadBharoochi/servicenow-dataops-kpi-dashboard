# ServiceNow Data Operations KPI Dashboard

A Power BI dashboard designed to provide operational and management insights into ServiceNow ticket resolution performance, workload distribution, team productivity, and service demand trends.

## Dashboard Preview

![Dashboard Overview](images/dashboard-overview.png)

---

## Project Overview

This project analyzes ServiceNow Data Operations ticket data through an interactive Power BI dashboard.

The solution enables stakeholders to monitor:

- Ticket resolution performance
- Weekly operational throughput
- Team productivity
- Workload distribution
- Ticket priority trends
- Service category demand

---

## Business Problem

Operations teams often generate large volumes of ServiceNow tickets but lack a centralized reporting solution to monitor performance effectively.

Key challenges included:

- Limited visibility into team productivity
- Difficulty identifying workload distribution
- Manual reporting processes
- Limited insight into operational trends

---

## Solution

Developed an interactive Power BI dashboard to consolidate ServiceNow ticket data into actionable performance metrics.

The dashboard delivers:

- Executive KPI reporting
- Weekly trend analysis
- Assignee performance tracking
- Priority monitoring
- Subject-based workload analysis

---

## Dashboard Features

### Executive KPIs

Tracks:

- Total Resolved Tickets
- Resolved This Week
- Resolved Last Week
- Week-over-Week Growth %

### Weekly Resolution Trends

Provides visibility into operational performance over time using rolling weekly ticket volumes.

### Assignee Analytics

Measures:

- Total tickets resolved by assignee
- Weekly assignee performance
- Top contributor identification

### Subject Analysis

Highlights high-volume service categories such as:

- Data Intake
- Data Loading
- Data Investigation
- Data Mapping

### Priority Analysis

Monitors ticket volume by:

- Critical
- High
- Moderate
- Low

---

## Data Model

### Fact Table

**All Data**

Primary fields:

| Field |
|---------|
| Resolved Date |
| Assigned To |
| Subject Assigned |
| Priority |

### Dimension Table

**Dim_Date**

Used for:

- Time intelligence
- Weekly calculations
- Trend reporting
- Relative date filtering

Relationship:

```text
Dim_Date[Date]
        |
        v
All Data[Resolved Date]
```

---

## Key DAX Measures

### Resolved Tickets

```DAX
Resolved Tickets =
COUNTROWS('All Data')
```

### Resolved This Week

```DAX
Resolved This Week =
VAR CurrentDate = TODAY()
VAR WeekStart =
    CurrentDate - WEEKDAY(CurrentDate,12) + 1

RETURN
CALCULATE(
    COUNTROWS('All Data'),
    FILTER(
        ALLSELECTED('All Data'),
        'All Data'[Resolved Date] >= WeekStart &&
        'All Data'[Resolved Date] < WeekStart + 7
    )
)
```

### Week-over-Week Growth

```DAX
Week-over-Week Growth % =
DIVIDE(
    [Resolved This Week] - [Resolved Last Week],
    [Resolved Last Week]
)
```

---

## Technologies Used

- Power BI Desktop
- DAX
- Power Query
- Data Modelling
- ServiceNow
- Microsoft Excel

---

## Skills Demonstrated

### Business Intelligence

- KPI Development
- Executive Reporting
- Dashboard Design
- Data Storytelling

### Analytics

- Operational Analytics
- Workforce Analytics
- Performance Measurement
- Trend Analysis

### Power BI

- DAX
- Time Intelligence
- Interactive Reporting
- Data Modelling
- Visual Design

---

## Business Impact

The dashboard provides management with a centralized view of operational performance and enables:

- Faster decision-making
- Improved workload visibility
- Data-driven resource planning
- Performance monitoring
- Operational trend analysis

---

## Repository Structure

```text
servicenow-dataops-kpi-dashboard/
│
├── README.md
├── docs/
├── images/
├── pbix/
│   └── ServiceNow_DataOps_KPI_Dashboard.pbix
└── pdf/
    └── ServiceNow_DataOps_KPI_Dashboard.pdf
```

---

## Future Enhancements

- SLA Compliance Tracking
- Resolution Time Analysis
- Backlog Monitoring
- Reopened Ticket Analysis
- Monthly Executive Summary Reporting

---

## Author

**Mogamad Bharoochi**

Power BI | Data Analytics | Business Intelligence | Reporting & Operations Analytics