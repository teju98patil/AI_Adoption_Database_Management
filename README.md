# AI Adoption and Workplace Productivity

### A Relational Data Management and Analytics System

**Author:** Tejaswini Patil  
**University:** Constructor University  
**Program:** M.Sc. Data Science for Society & Business  
**Course:** Database Management Tools in Python  
**Semester:** Fall 2026

## Project Overview

This project demonstrates relational database management,
object-oriented programming and numerical data analysis
using Python.

A synthetic dataset on AI agent adoption and workplace
productivity is used to develop a structured SQLite database
and examine relationships between AI usage, time savings,
task automation and productivity changes.

## Project Objectives

- Clean and validate structured workplace data.
- Design and implement a normalized relational database.
- Demonstrate CRUD operations and analytical SQL queries.
- Implement Stack and Queue using object-oriented programming.
- Perform numerical analysis using NumPy.
- Create meaningful visualizations using Matplotlib.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.12 | Programming |
| Pandas | Data cleaning and preparation |
| SQLite | Relational database management |
| SQL | Data retrieval and manipulation |
| NumPy | Numerical analysis |
| Matplotlib | Data visualization |
| KaggleHub | Dataset acquisition |
| Quarto | Reproducible reporting |
| Jupyter Notebook | Interactive code execution |

## Dataset

- Source: Kaggle
- Period: 2024–2026
- Observations: 523
- Variables: 22
- Data type: Synthetic data

[Original Dataset](https://www.kaggle.com/datasets/eishatuzzuhra/ai-agent-adoption-and-workplaceproductivity20242026)

## Project Components

### Part 1: Database Management

- Data quality assessment and cleaning
- Relational database design
- Database normalization
- Entity Relationship Diagram
- Primary and foreign keys
- CRUD operations
- Analytical SQL queries
- Database indexing
- Integrity validation

### Part 2: Object-Oriented Programming

- DataStructure parent class
- Stack implementation using LIFO
- Queue implementation using FIFO
- Inheritance and code reuse
- Functional testing
- Time complexity comparison

### Part 3: Numerical Analysis and Visualization

- Descriptive statistics
- Productivity comparison across AI usage levels
- Pearson correlation analysis
- Horizontal bar chart
- Box plot
- Scatter plot

## Key Findings

| Indicator | Result |
|---|---:|
| Average automated tasks | 33.17 |
| Average weekly hours saved | 6.88 |
| Average productivity change | 10.26% |
| Highest average weekly time savings | 11.43 hours |
| Productivity change at very high AI usage | 23.03% |
| Correlation between time savings and productivity | 0.563 |

These results describe patterns within a synthetic dataset
and should not be interpreted as causal or representative
real-world findings.

## Visualizations

### Average Weekly Time Savings by AI Agent

![Time Savings](outputs/figures/01_agent_time_savings.png)

### Productivity Across AI Usage Levels

![Productivity Distribution](outputs/figures/02_usage_productivity.png)

### Relationship Between Time Savings and Productivity

![Correlation Analysis](outputs/figures/03_time_productivity.png)

## Project Structure

```text
AI_Adoption_Database_Management/
├── data/
│   ├── AI_Agent_Adoption_Workplace_Productivity_2024_2026.csv
│   └── ai_adoption_cleaned.csv
├── database/
│   └── ai_adoption.db
├── outputs/
│   └── figures/
├── ai_adoption_database.qmd
├── ai_adoption_database.ipynb
├── ai_adoption_database.html
├── ai_adoption_database.pdf
├── requirements.txt
└── README.md
```

## Installation and Reproduction

Python 3.12 is recommended.

Install the required libraries:

```bash
python -m pip install -r requirements.txt
```

Open the Jupyter Notebook:

```bash
python -m notebook
```

Run all notebook cells from top to bottom.

Alternatively, with Quarto installed, render the HTML report:

```bash
quarto render ai_adoption_database.qmd --to html
```

The original dataset is downloaded automatically if it is
not available in the data directory.

## Validation

- Five relational database tables
- 523 adoption records
- Zero foreign key violations
- All CRUD operations passed
- All Stack and Queue tests passed
- 55 executed notebook code cells
- Zero notebook execution errors

## Limitations

The dataset is synthetic, and some categories contain
limited observations. Missing measurements are preserved,
and the analytical findings do not establish causal
relationships.

## Author

Tejaswini Patil

M.Sc. Data Science for Society & Business

Constructor University