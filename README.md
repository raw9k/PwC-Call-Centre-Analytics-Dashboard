# PwC Switzerland Power BI Virtual Case Experience — Call Centre Trends

## Project Overview

This project is part of the **PwC Switzerland Power BI in Data Analytics Virtual Case Experience**, completed through the Forage virtual experience program.

The project focuses on **Call Centre Trends**, using Power BI to transform call centre data into interactive dashboards that provide insights into customer service performance, agent efficiency, call volumes, resolution rates, and customer satisfaction.

The dashboard is designed to help business stakeholders understand:

* Call centre performance
* Answered and unanswered calls
* Call resolution rates
* Average speed of answer
* Customer satisfaction
* Monthly and daily call trends
* Individual agent performance
* Topic-wise call resolution

The analysis demonstrates how business data can be transformed into interactive visualizations to support **data-driven operational decision-making**.

<p align="center">
    <img src="Visuals/Page1.jpeg" alt="Call Centre Trends Dashboard" style="width: 90%"/>
</p>

---

## Business Objective

The primary objective of this analysis is to provide management with a clear view of call centre performance and identify areas where customer service operations can be improved.

The dashboard helps answer questions such as:

* What percentage of calls are being answered?
* What percentage of calls are being resolved?
* How quickly are calls being answered?
* What is the average customer satisfaction rating?
* How does call volume change over time?
* Which agents handle the highest number of calls?
* Which agents have better satisfaction ratings?
* How does agent performance vary with average handle time?
* Which topics generate the highest number of calls?
* Which topics have better or lower resolution rates?

---

# Dashboard Overview

The Power BI report consists of **two analytical pages**, each focusing on a different aspect of call centre performance.

---

# 1. Call Centre Overview

The first dashboard provides a high-level overview of call centre performance.

It combines key performance indicators, call trends, and agent-level statistics into a single interactive dashboard.

### Key KPIs

The dashboard tracks the following major metrics:

| KPI                         |         Value |
| --------------------------- | ------------: |
| Answered Calls              |        81.08% |
| Unanswered Calls            |        18.92% |
| Resolved Calls              |        72.92% |
| Average Speed of Answer     | 67.52 seconds |
| Average Satisfaction Rating |      3.40 / 5 |
| Total Answered Calls        |         4,054 |
| Total Unanswered Calls      |           946 |
| Total Resolved Calls        |         3,646 |

These KPIs provide an immediate overview of customer service performance.

### Interactive Filters

The dashboard includes filters for:

* **Topic**
* **Agent**
* **Date**

These filters allow users to dynamically explore call centre performance for specific agents, topics, and time periods.

### Call Volume Analysis

The **No. of Calls Per Month** visualization compares answered and unanswered calls across:

* January
* February
* March

This helps identify changes in call volume and answer rates over time.

### Agent Statistics

The agent statistics table provides a detailed comparison of individual agents using:

* Answered calls
* Unanswered calls
* Resolved calls
* Average satisfaction rating
* Average speed of answer

This allows management to compare agent performance and identify potential areas for improvement.

### Dashboard Preview

<p align="center">
    <img src="Visuals/Page1.jpeg" alt="Call Centre Overview Dashboard" style="width: 90%"/>
</p>

---

# 2. Agent & Topic Analysis

The second dashboard provides a deeper analysis of **agent performance, daily call activity, customer satisfaction, and call topics**.

### Agent Performance

The **Agent Performance** scatter plot compares:

* Average Handle Time
* Number of Calls Answered

This helps identify differences in agent workload and handling efficiency.

The visualization enables stakeholders to examine the relationship between the number of calls answered and the average time spent handling calls.

### Call Analysis by Day

The **Call Analysis by Day** visualization tracks daily:

* Total call volume
* Answered calls
* Resolved calls

This helps identify changes and fluctuations in call centre activity throughout the period.

### Agent Satisfaction Rating

The **Agents Satisfaction Rating** visualization compares the average satisfaction rating across individual agents.

The dashboard shows variation in satisfaction scores between agents, allowing management to identify relatively higher- and lower-performing groups.

### Topic-wise Analysis

The **Topic-wise Analysis** compares answered and unresolved calls across different customer service topics, including:

* Streaming
* Technical Support
* Payment Related
* Admin Support
* Contract Related

This provides insight into which types of customer queries generate higher call volumes and how effectively those calls are resolved.

### Dashboard Preview

<p align="center">
    <img src="Visuals/Page2.jpeg" alt="Agent and Topic Analysis Dashboard" style="width: 90%"/>
</p>

---

# Key Insights

The dashboard provides several useful operational insights.

### Call Performance

The call centre answered approximately **81% of incoming calls**, while approximately **19% remained unanswered**.

The overall resolution rate was approximately **73%**, indicating that a substantial proportion of calls were successfully resolved.

### Response Speed

The overall average speed of answer was approximately **67.52 seconds**.

This metric can be used to monitor customer waiting time and evaluate call centre responsiveness.

### Customer Satisfaction

The overall average satisfaction rating was **3.40 out of 5**.

Comparing satisfaction across agents provides a way to identify differences in customer experience and potential areas for service improvement.

### Agent Performance

The dashboard shows variation in both:

* Number of calls answered
* Average handle time

This enables management to compare workload and handling efficiency across agents.

### Topic Analysis

The topic-wise analysis shows differences in call volumes and resolution performance across customer service categories.

This can help management identify topics that may require:

* Additional staffing
* Better documentation
* Process improvements
* Improved customer support resources

---

# Tools & Technologies

| Category              | Technology                              |
| --------------------- | --------------------------------------- |
| Business Intelligence | Power BI                                |
| Data Transformation   | Power Query                             |
| Data Analysis         | DAX                                     |
| Data Visualization    | Power BI                                |
| Dashboard Development | Power BI                                |
| Interactive Filtering | Power BI Slicers                        |
| Case Experience       | PwC Switzerland Virtual Case Experience |

---

# Analytics Workflow

The project follows a business-oriented data analytics workflow:

```text
Raw Call Centre Data
        ↓
Data Cleaning & Transformation
        ↓
Data Analysis
        ↓
DAX Measures & KPIs
        ↓
Interactive Visualizations
        ↓
Dashboard Development
        ↓
Business Insights
        ↓
Data-Driven Decision Making
```

---

# Skills Demonstrated

This project demonstrates practical experience in:

* Power BI
* Power Query
* DAX
* Data Cleaning
* Data Transformation
* KPI Development
* Interactive Dashboard Design
* Data Visualization
* Business Analytics
* Call Centre Analytics
* Agent Performance Analysis
* Customer Satisfaction Analysis
* Operational Performance Analysis
* Business Data Storytelling

---

# Project Structure

```text
PwC-PowerBI-Call-Centre-Trends/
│
├── Visuals/
│   ├── Page1.jpeg
│   └── Page2.jpeg
│
├── Call Centre Trends.pbix
│
└── README.md
```

> If your `.pbix` file has a different filename, replace `Call Centre Trends.pbix` with the exact filename in your repository.

---

# Installation & Usage

## Prerequisites

**Microsoft Power BI Desktop** is required to open and interact with the dashboard.

Power BI Desktop can be downloaded from the official Microsoft website.

## Usage

1. Clone or download this repository.
2. Install Microsoft Power BI Desktop.
3. Open the `.pbix` file.
4. Navigate between the two dashboard pages.
5. Use the available filters to explore the data.
6. Interact with the visualizations to analyze call centre performance.

---

# Dashboard Pages

| Page   | Focus                  |
| ------ | ---------------------- |
| Page 1 | Call Centre Overview   |
| Page 2 | Agent & Topic Analysis |

### Page 1 — Call Centre Overview

Provides a high-level view of:

* Answered calls
* Resolved calls
* Average speed of answer
* Average satisfaction rating
* Monthly call volume
* Agent statistics

### Page 2 — Agent & Topic Analysis

Provides detailed analysis of:

* Agent performance
* Average handle time
* Daily call trends
* Agent satisfaction
* Topic-wise answered and unresolved calls

---

# Business Impact

This project demonstrates how Power BI can transform operational call centre data into **actionable business intelligence**.

The dashboard enables stakeholders to:

* Monitor call centre KPIs
* Identify operational performance gaps
* Compare individual agent performance
* Track customer satisfaction
* Analyze daily and monthly call patterns
* Identify high-volume customer service topics
* Support data-driven workforce and service decisions

By combining KPIs, interactive filters, comparative visualizations, and detailed tables, the dashboard provides both a **high-level management view** and a **deeper operational analysis**.

---

# PwC Virtual Case Experience

This project was completed as part of the:

**PwC Switzerland — Power BI in Data Analytics Virtual Case Experience**

The experience focuses on applying Power BI and data analytics techniques to practical business problems.

---

## Author

**Rounak Kumar**

Data Science | Data Analytics | Machine Learning | Business Intelligence

**Portfolio:** heyrounak.me

---

## Disclaimer

This project was completed as part of a **virtual case experience** and is intended for educational and portfolio purposes.
