# Data Analyst Job Market in Germany (2023)

## Table of Contents
- [Data Analyst Job Market in Germany (2023)](#data-analyst-job-market-in-germany-2023)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Objectives](#objectives)
  - [Tools \& Libraries](#tools--libraries)
  - [Introduction \& Context](#introduction--context)
  - [Dataset \& Preparation](#dataset--preparation)
  - [Salary Landscape](#salary-landscape)
    - [Top 3 Best-Paying Data Roles in Germany](#top-3-best-paying-data-roles-in-germany)
  - [Skills Demand \& Supply](#skills-demand--supply)
    - [Most In-Demand Skills Across the Top 3 Data Roles (Germany)](#most-in-demand-skills-across-the-top-3-data-roles-germany)
    - [Most In-Demand Skills for Data Analysts](#most-in-demand-skills-for-data-analysts)
    - [Highest-Paying Skills for Data Analysts](#highest-paying-skills-for-data-analysts)
    - [Salary vs. Demand: The Sweet Spot](#salary-vs-demand-the-sweet-spot)
    - [Salary Differences by Job Schedule Type and Common Skills](#salary-differences-by-job-schedule-type-and-common-skills)
  - [Employer \& Job Posting Trends](#employer--job-posting-trends)
    - [Top Hiring Companies](#top-hiring-companies)
    - [Top Job Posting Platforms](#top-job-posting-platforms)
  - [Education Requirements](#education-requirements)
    - [Degree Mentions in Job Postings](#degree-mentions-in-job-postings)
  - [Career Strategies](#career-strategies)
    - [Based on the findings:](#based-on-the-findings)
  - [Key Takeaways](#key-takeaways)
  - [Appendix](#appendix)
  - [Challenges \& Limitations](#challenges--limitations)



## Overview
This project examines the German job market for Data Analysts in 2023, uncovering the most in-demand and highest-paying skills, as well as hiring trends and salary patterns.  
It’s part of my data analysis portfolio, designed to both showcase my technical skills and guide career decisions for aspiring Data Analysts in Germany.

All insights here are specific to the Data Analyst role, except where a direct comparison is made to other top data jobs.

**Project Notebooks:**
- [Data Preparation Notebook](notebooks/data_preparation.ipynb)
- [Analysis Notebook](notebooks/analysis.ipynb)

## Objectives
For the Data Analyst role in Germany, the analysis answers:

1. **Skill Demand:** What are the most in-demand tools and technologies?
2. **Skill Salary Impact:** Which skills offer the best combination of high demand and high pay?
3. **Hiring Landscape:** Who are the main employers, and which job platforms are they using?
4. **Work Flexibility:** How does job schedule type (Full-time, Part-time, Contractor, etc. ) affect salaries and skills needed?
5. **Education Requirements:** How often is a degree mentioned as a requirement?
6. **Market Competitiveness:** How do Data Analyst salaries compare to other top data jobs?


## Tools & Libraries
- **Python**
- **Pandas** – Data manipulation
- **Matplotlib** & **Seaborn** – Data visualization
- **Jupyter Notebook**


## Introduction & Context
Germany’s data job market in 2023 reflects the country’s strong Recruitment and Human Resources, industrial, financial, and technology sectors.  
Roles like Data Analyst are in high demand due to the digital transformation of manufacturing (Industry 4.0), expansion in fintech, and a push toward AI adoption.  
This analysis focuses on Data Analyst roles while comparing with Data Scientist and Data Engineer salaries for context.


## Dataset & Preparation

**Data Source:**  
- Sourced from [Luke Barousse’s Python Course](https://www.lukebarousse.com/python)  
- Global dataset filtered to jobs in **Germany**  
- Focus: `job_title_short = "Data Analyst"`

**Cleaning & Preparation Steps:**  
1. Filtered jobs to only Data Analyst postings in Germany.
2. Converted stringified lists/dicts to Python objects.
3. Parsed date columns to datetime format.
4. Standardized skill names.
## Salary Landscape

### Top 3 Best-Paying Data Roles in Germany
![Top Roles Salary Chart](./visuals/top_3_data_roles_in_germany.png)

**What this chart shows:**  
Median annual salaries for the top three data roles in Germany: Data Scientist, Data Engineer, and Data Analyst.

**Key insights:**  
- Data Engineers lead with 132K median salary  
- Data Scientists follow with 148K  
- Data Analysts average 104K  

**Implications:**  
While Data Analysts earn less on average, targeted upskilling (cloud, big data, ML tools) can close the gap.

**Code to Generate this Plot**
```python
sns.barplot(
    x=top_3_medians.values(),
    y=top_3_medians.keys(),
    hue=top_3_medians.values(),
    palette=cmap,
    legend=False,
)

plt.show()
```
## Skills Demand & Supply
### Most In-Demand Skills Across the Top 3 Data Roles (Germany)
![Most In-Demand Skills by Role](visuals/most_in_demand_skills_for_top_3_data_roles_in_germany.png)

**What this chart shows:**  
A side-by-side comparison of the most frequently mentioned skills in job postings for **Data Analyst, Data Scientist, and Data Engineer** roles in Germany (2023). The plot highlights the top skills per role and the overlap across roles.

**Key insights:**
- **Shared core:** SQL and Python consistently appear across all three roles, forming the common technical baseline of the modern data stack.
- Data Analyst (DA): Emphasizes SQL, Excel, and BI tools (Tableau/Power BI). Visualization and stakeholder reporting skills are disproportionately represented vs. the other roles.
- **Data Scientist (DS):** Skews toward Python + ML/Stats (e.g., scikit-learn, occasional TensorFlow/PyTorch mentions), with SQL still common for data access.
- **Data Engineer (DE):** Strong presence of SQL, Python, big-data frameworks (Spark), and cloud platforms (AWS/Azure/Databricks/Snowflake), reflecting pipeline and platform responsibilities.
- **Role differentiation:**  
  - BI/Visualization tools concentrate in Data Analyst postings.  
  - ML frameworks concentrate in Data Scientist postings.  
  - Big-data + cloud concentrate in Data Engineer postings.  
- **Practical overlap:** Many postings even for Data Scientist and Data Engineers still list SQL, underscoring its cross-role importance.

**Implications:**
- **Entry strategy (Data Analyst):** Anchor on SQL + Excel + a BI tool (Tableau/Power BI). Add **Python** to unlock automation and analytics depth.
- **Pivot paths:**  
  - **Data Analyst to Data Scientist:** Layer statistics + ML (scikit-learn) on top of SQL/Python.  
  - **Data Analyst → Data Engineer**: Layer Spark + cloud (AWS/Azure) + data modeling/ETL on top of SQL/Python.  
- **Hiring signal:** Tailor your CV to the role’s distinctive stack while showcasing the shared core (SQL/Python) to pass baseline screens.

**Code to Generate this Plot**
```python
sns.set_theme("notebook", style="whitegrid")
for i, role in enumerate(top_3_roles):
    plot_data = (
        df_grouped[df_grouped["job_title_short"] == role]
        .sort_values(by="size", ascending=False)
        .head()
    )

    sns.barplot(
        data=plot_data,
        x="likelihood",
        y=plot_data["job_skills"].str.upper(),
        hue="likelihood",
        hue_norm=norm,
        palette=cmap,
        ax=ax[i],
        legend=False,
    )
```

### Most In-Demand Skills for Data Analysts
![Most In-Demand Analysis Skills in Germany](visuals/top_data_analyst_skills.png)
**What this chart shows:**

Frequency of specific skills in Data Analyst job postings in Germany.

**Key insights:**

 - SQL appears in over 60% of postings — by far the most critical skill.

 - Excel, Python, Tableau, and Power BI round out the top five.

 - Visualization tools remain essential alongside technical querying.

**Implications:**

Mastery of SQL is non-negotiable. Pairing it with Python and a BI tool increases marketability.

**Code to Generate this Plot**
```python
sns.barplot(
    data=df_grouped_da,
    x="likelihood",
    y=df_grouped_da["job_skills"].str.upper(),
    hue="likelihood",
    palette=cmap,
    legend=False,
)
```

### Highest-Paying Skills for Data Analysts
![Top Paying Data Analyst Skills](visuals/top_paying_data_analyst_skills.png)

**What this chart shows:**

Median salaries for German Data Analyst jobs that require specific skills.

**Key Insights:**

- **Cloud and Big Data Skills Command a Premium:** Skills in cloud platforms like AWS and Azure, and big data tools like Databricks, Snowflake, and Spark are associated with significantly higher median salaries.

- **Specialized ML Skills are Lucrative:** Niche machine learning tools such as TensorFlow and PyTorch also lead to higher pay. Although these skills may be less common for a typical Data Analyst role, they offer a clear salary advantage when they are required.

**Implications:**

While foundational skills like SQL and Python are essential, adding skills in cloud and big data technologies is the most direct way to increase your earning potential as a Data Analyst.

**Code to Generate this Plot**
```python
plot_d2 = (
    df_grouped[
        (df_grouped["job_title_short"] == "Data Analyst")
        & (df_grouped["median"].notna())
    ]
    .sort_values("median", ascending=False)
    .head(20)
)
plt.figure(figsize=(10, 6))
sns.set_theme("notebook", style="whitegrid")
sns.barplot(
    data=plot_d2,
    x="median",
    y=plot_d2["job_skills"].str.upper(),
    hue="median",
    palette=cmap,
    legend=False,
)
```

### Salary vs. Demand: The Sweet Spot
![Salary vs Demand Scatter Plot](visuals/german_data_analyst_demand_and_salary_scatter_plot.png)

**What this chart shows:**

Scatter plot comparing skill demand (percentage of postings) to median salary.

**Key insights:**

- SQL and Python sit in the high-demand/high-salary quadrant.

- Excel is high-demand but lower pay ie. critical but not a differentiator.

- Cloud tools are low-demand but high-pay (useful for standing out).

**Implications:**

Focus on a core of SQL + Python, then branch into cloud for differentiation.

**Code to Generate this Plot**
```python
sns.scatterplot(data=df_likely, x="median", y="likelihood", hue="job_cat", s=100)
texts = []
for i, text in enumerate(df_likely["job_skills"]):
    texts.append(
        plt.text(
            df_likely.iloc[i]["median"],
            df_likely.iloc[i]["likelihood"],
            text.upper(),
            fontsize=12,
        )
    )

adjust_text(texts, arrowprops=dict(arrowstyle="-|>", lw=0.9, ls="--", color="grey"))
plt.title(
    "Demand vs. Salary for In-Demand Data Analyst Skills in the German Job Market",
    fontsize=17,
)
```

### Salary Differences by Job Schedule Type and Common Skills
![Data analyst salary and opening distribution by Job Schedule Type](visuals/data_analyst_job_schedule_dist.png)
![Heatmap of Job Schedule Type, Salary and Common Skills](visuals/heatmap_of_jst_and_top_skills.png)
**What this chart shows:**

A chart comparing the median salary differences between various job schedule types (e.g., full-time, contract, part-time), and a heat map for their common skills among the top schedule types.

**Key insights:**

- Data Analysts receive higher salaries in contract roles compared to full-time positions.

- Core skills like SQL and Python show smaller salary variation between schedule types.


**Implications:**

Full time roles are still the most prevalent and salary increase in other job schedule types are not proportional to their drop in demand. SQL and Python remain core amongst all job schedule types.

**Code to Generate these Plots**

Data analyst salary and opening distribution by Job Schedule Type
```python
fig, ax = plt.subplots(2, 1, figsize=(10, 6))
sns.barplot(
    data=jst_group,
    y=jst_group["job_schedule_type"],
    x="percentage",
    hue=jst_group["job_schedule_type"],
    palette=color_map,
    ax=ax[0],
)
ax[0].set_xscale("log")
ax[0].set_title("Data Analyst Job Schedule Type Distribution in Germany", fontsize=14)
sns.despine(ax=ax[0])

plot2 = jst_group.sort_values("median", ascending=False)

sns.barplot(
    data=plot2,
    x=plot2["median"],
    y=plot2["job_schedule_type"],
    hue="job_schedule_type",
    palette=color_map,
    ax=ax[1],
    legend=False,
)

ax[1].set_title(
    "Data Analyst Job Schedule Type Salary Distribution in Germany", fontsize=14
)
sns.despine(ax=ax[1])
fig.suptitle(
    "Overview of Data Analyst Job Schedule Types and Their Salary Distribution in Germany",
    fontsize=17,
)
plt.show()
```
Heatmap of Job Schedule Type, Salary and Common Skills
```python
sns.heatmap(
    data=jst_pivot,
    cmap=cmap,
    linewidths=1,
    linecolor="gray",
    square=True,
    ax=ax,
    cbar_kws={"shrink": 0.8},
)
plt.title(
    "Median Salary Distribution Across Job Schedule Types and Top Mutual Job Skills",
    fontsize=15,
)
plt.show()
```
## Employer & Job Posting Trends
### Top Hiring Companies
![Top Hiring Companies](visuals/top_20_hiring_companies.png)
**What this chart shows:**

Companies with the most Data Analyst postings in Germany.

**Key insights:**

- Major employers include: Workwise GmbH, Bosche Gruppe, Deutsche Bahn AG, Amadues FiRe AG, Stepstone GmbH, Hays AG

- Recruitment and Human Resources giants dominate hiring

**Implications:**

Tailor applications to target industries and customize your CV for their data needs.

**Code to Generate this Plot**
```python
sns.barplot(
    data=df_t_20,
    x="count",
    y=df_t_20.index,
    hue="count",
    palette=cmap,
    legend=False,
)
plt.show()
```

### Top Job Posting Platforms
![Top Job Posting Platforms](visuals/top_20_data_analyst_job_advert_channels.png)
**What this chart shows:**

Distribution of platforms used for job postings.

**Key insights:**

- BeBee and LinkedIn dominate postings

- Company websites and Glassdoor contribute smaller shares

**Implications:**

Job alerts on BeBee and LinkedIn will capture most opportunities.

**Code to Generate this Plot**
```python
sns.barplot(
    data=df_t_a20,
    x="count",
    y=df_t_a20.index.str.replace("via ", ""),
    hue="count",
    palette=cmap,
    legend=False,
)
plt.title(
    ("Top 20 Data Analyst Job Advertising Channels in Germany"),
    fontsize=18,
)
```

## Education Requirements
### Degree Mentions in Job Postings
![Degree Requirement Pie Chart](visuals/deg_requirement_pie.png)
**What this chart shows:**

Percentage of postings that mention a degree requirement.

**Key insights:**

- ~32% of postings do not mention a degree

- Skills-first hiring is becoming more common

**Implications:**

Strong portfolios and projects can compensate for lack of formal education.

**Code to Generate this Plot**
```python
plt.figure(figsize=(5, 5))
ax = df_deg.plot(
    kind="pie",
    labels=["Requires Degree", "No degree Requirement"],
    autopct="%1.1f%%",
    startangle=90,
)
plt.title("Degree Requirement for Data Analyst Roles in Germany", fontsize=16)
plt.show()
```
## Career Strategies
### Based on the findings:

**Core Skills Path:**

- SQL + Excel + Python as non-negotiable entry skills

- Add Tableau or Power BI for reporting work

**Cloud-Enhanced Path:**

- Core skills + AWS/Azure/Snowflake/BigQuery for higher salary potential.

**Analytics-Engineering Hybrid Path:**

- Core skills + data engineering tools (Spark, Databricks) + cloud for maximum flexibility and pay.

## Key Takeaways
- SQL is the universal language for Data Analysts in Germany.

- Cloud tools, though less in demand, significantly raise earning potential.

- Industry targeting matters: Recruitment and Human Resources dominate job postings.
  
- Part-time and Contract roles are both higher paying and more competitive.

- Degree requirements are softening in favor of demonstrable skills.

## Appendix
**Limitations:**

- Salary figures are estimates and may be skewed by outliers.

- Skill frequency is based on explicit mentions in postings.

## Challenges & Limitations
**Data Availability & Completeness:**
 - Only a subset of postings included salary data.

 - Some fields like job type or degree requirements were missing.

**Geographical Filtering:**

 - Limiting to Germany reduced dataset size and increased sensitivity to outliers.

**Skill Mention Bias:**

 - Skills are counted only if explicitly listed.

 - Similar skills may be listed under different names.

**Salary Estimates:**

 - Salary data may differ from actual pay.

 - Currency conversions may introduce inaccuracies.

**Time Frame:**

 - Data covers only 2023, so no multi-year trends are shown.