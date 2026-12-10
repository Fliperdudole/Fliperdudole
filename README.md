
# Hi, I'm Brandon

I'm a data engineer in Nashville, TN. I spend most of my time building data pipelines, warehouses, and Power BI reports. I care a lot about where the numbers come from, so I make a point of tracing results back to their source before they go out.

## Work

**Data Engineer — Healthcare Realty Trust**  
*July 2026 – Present*

I manage the company's Microsoft Fabric environment. Most of my work involves:

- Building metadata-driven Data Factory pipelines to load property and lease data into bronze and silver layers.
- Developing Power BI semantic models and paginated reports using T-SQL.
- Writing Python and SQL tools to rebuild investor reporting from source data and check it against published figures.

**Sales Analyst — The Cook and Boardman Group**

I worked with branch sales operations in Dynamics 365 and built dashboards in both Salesforce and Dynamics 365. I also replaced more than 40 paid subscriptions with tools I built using Power Automate, Excel, and VBA. That saved the company around $20,000 a year.

**Operations Associate, Process Automation and Data Analytics — Amazon**

I wrote Python scripts to automate data entry and report generation, reducing manual processing time by about 50%.

## Technologies

- **Data:** Microsoft Fabric, Data Factory, Lakehouse, Warehouse, OneLake, SQL Server, PostgreSQL, REST APIs, Kimball dimensional modeling
- **Languages:** T-SQL, Python, DAX, Power Query M, TypeScript, VBA, C++
- **BI:** Power BI, semantic models, XMLA/TOM, paginated reports, Excel, Tableau
- **Development:** FastAPI, React, React Native (Expo), Cloudflare Workers, Git, GitHub Actions
- **Testing:** pytest, Vitest, Playwright

## Things I've been building

These projects are in private repositories, but I'm happy to talk through how they're built.

**Risanu**

I built Risanu for my family's barber and salon supply business. It's been live since November 2026 and handles sales, inventory, and customer balances.

It includes an offline-first Android app built with Expo and React Native, a customer portal in English and Spanish, an admin console, and an API running on Cloudflare Workers.

The backend is a TypeScript monorepo. I keep money in integer cents, calculate inventory costs using FIFO batches, and record changes as append-only records rather than overwriting history.

**job-hunter**

I got tired of managing job applications manually, so I built a set of tools to handle most of the repetitive work.

A daily GitHub Action collects job postings from public job boards. Claude Code evaluates the listings and prepares tailored resumes and cover letters using a fact bank so the information stays consistent. A Playwright helper fills out applications on Greenhouse, Lever, Ashby, and Workable for me to review and submit. It also tracks applications through email.

Built with Python and currently has more than 580 tests.

**1099 tracker** *(in progress)*

An app I'm building for a tax practice. Its clients, many of them delivery drivers, can keep track of income, receipts, and mileage throughout the year. The goal is to make tax time easier by giving their preparer an organized year-end package.

Built with TypeScript using many of the same patterns as Risanu.

## From college

- [Collegiate Compass](https://github.com/Fliperdudole/collegiate-compass) — Led a 15-person team that built a college-matching platform in 24 hours. Won the HackMT Hacker's Choice Award.
- [HealthVault Hub](https://github.com/Fliperdudole/Healthcare-Database-System) — Team-built healthcare database system using MySQL, PHP, and JavaScript, with patient and admin portals.
- [Riot Patch Notes Bot](https://github.com/Fliperdudole/Riot-Patch-Notes-Discord-Bot) — Python Discord bot that monitors Valorant and League of Legends patch notes.
- [Logisim Computer](https://github.com/Fliperdudole/Logisim-Computer) — Built a simple computer from logic gates in Logisim, along with programs to run on it.
- [C++ OOP](https://github.com/Fliperdudole/CPP-OOPs) · [x86-64 Assembly](https://github.com/Fliperdudole/Assembly-Programs)

**Education:** B.S. Computer Science, Middle Tennessee State University (2024)  
**Certifications:** Microsoft Azure Fundamentals (AZ-900), Six Sigma  
**Languages:** English and Spanish

## Contact

[LinkedIn](https://linkedin.com/in/justbrandonrs)
