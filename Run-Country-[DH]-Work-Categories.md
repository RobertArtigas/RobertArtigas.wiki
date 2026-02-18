# Employment Categories and Federal Dataset Mapping

## Employment Categories Reference Table

| Category | Definition | Primary Federal Dataset | Notes |
|:---------|:-----------|:------------------------|:------|
| Civilian Labor Force | Persons age 16+ either employed or unemployed and actively seeking work. | CPS | Core labor force measure used for unemployment rate. |
| Employed Persons | Individuals who performed any paid work or worked unpaid in family business during reference week. | CPS | Includes full-time and part-time employment. |
| Unemployed Persons | Individuals without a job who actively searched for work and are available to work. | CPS | Excludes discouraged workers unless specified. |
| Not in Labor Force | Individuals not employed and not actively seeking work. | CPS | Includes retirees, students, homemakers, discouraged workers. |
| Labor Force Participation Rate | Labor force as a percentage of civilian noninstitutional population. | CPS | Measures engagement in labor market. |
| Employment-Population Ratio | Employed persons as percentage of civilian population. | CPS | Indicates employment intensity independent of unemployment rate. |
| Full-Time Employment | Persons working 35 hours or more per week. | CPS | Standard threshold for full-time status. |
| Part-Time Employment | Persons working fewer than 35 hours per week. | CPS | Includes voluntary and involuntary part-time. |
| Involuntary Part-Time Employment | Individuals working part-time for economic reasons. | CPS | Indicator of labor underutilization. |
| Multiple Jobholders | Employed persons holding more than one job. | CPS | Reflects income supplementation behavior. |
| Self-Employed | Individuals working for profit or fees in own business. | CPS | Includes incorporated and unincorporated. |
| Wage and Salary Workers | Individuals working for private or government employer. | CPS | Excludes self-employed without payroll status. |
| Government Employment (Federal, State, Local) | Employment within government entities at all levels. | CES | Payroll-based measure of public employment. |
| Private Sector Employment | Employment in private non-government establishments. | CES | Establishment-based payroll measure. |
| Nonfarm Payroll Employment | Total payroll employment excluding farm sector. | CES | Headline monthly employment indicator. |
| Farm Employment | Employment within agricultural sector. | CPS | Farm excluded from CES payroll survey. |
| Industry Employment (NAICS-based) | Employment classified by industry under NAICS. | CES | Establishment-based industry employment counts. |
| Occupational Employment (SOC-based) | Employment classified by occupation under SOC system. | OEWS | Provides wage and employment estimates by occupation. |
| Union Membership | Employed persons who are union members or covered by union contract. | CPS | Annual union membership supplement. |
| Long-Term Unemployment | Unemployed persons jobless 27 weeks or more. | CPS | Indicator of persistent labor market weakness. |
| Discouraged Workers | Persons not seeking work due to belief no jobs available. | CPS | Subset of marginally attached workers. |
| Marginally Attached Workers | Individuals wanting work, available, but not recently searching. | CPS | Included in broader U-6 measure. |
| Job Openings | Number of unfilled positions actively recruiting. | JOLTS | Measures labor demand conditions. |
| Hires | Additions to payroll during month. | JOLTS | Indicates job creation flow. |
| Separations | Total employment terminations. | JOLTS | Includes quits, layoffs, discharges. |
| Layoffs and Discharges | Involuntary separations initiated by employer. | JOLTS | Indicator of labor market stress. |
| Quits | Voluntary separations by employees. | JOLTS | Indicator of worker confidence. |
| Average Hourly Earnings | Average wage paid per hour to employees. | CES | Key wage growth indicator. |
| Average Weekly Hours | Average weekly hours worked by employees. | CES | Used to gauge labor demand intensity. |
| Employment by Educational Attainment | Employment distribution by highest level of education completed. | CPS | Reflects skill-based labor outcomes. |
| Employment by Age | Employment distribution by age groups. | CPS | Used for demographic labor analysis. |
| Employment by Gender | Employment distribution by gender. | CPS | Measures gender labor participation gaps. |
| Employment by Race/Ethnicity | Employment distribution by race and ethnicity. | CPS | Used for equity and disparity analysis. |
| Employment by Geographic Area (State, Metro, County) | Employment and unemployment statistics by location. | LAUS / QCEW | LAUS for unemployment rates; QCEW for payroll counts. |
| Business Establishments and Employment Counts | Establishment counts and associated employment totals. | QCEW / BED | QCEW for level; BED for dynamic changes. |
| | | | |
| Over Employed | More Hours than are wanted | | Salaried or hourly individual working overtime hours and not being paid for overtime hours. |
| Under Employed | Less Hours than are wanted | | Individual not working enough hours. |
| GIG Employed | Unknown number of hours| | Working job based on service paid when you complete job. |
| Household Employed | Unknown number of hours | | Not paid for the hours worked. |
| Traditional Spouse Employed | Unknown number of hours | | Not paid for the hours worked. |
| Multi-Job Employed | Unknown number of hours | | Working multiple jobs due to personal requirements. |

---

## Dataset Reference Guide

| Dataset | Full Name | Producing Agency | Primary Coverage | Typical Use |
|:--------|:----------|:-----------------|:-----------------|:------------|
| CPS | Current Population Survey | U.S. Census Bureau & BLS | Household-based labor force data | Unemployment rate, labor force measures |
| CES | Current Employment Statistics | Bureau of Labor Statistics | Establishment payroll survey | Monthly payroll employment and wages |
| JOLTS | Job Openings and Labor Turnover Survey | Bureau of Labor Statistics | Job openings and worker flows | Labor demand and turnover analysis |
| QCEW | Quarterly Census of Employment and Wages | Bureau of Labor Statistics | Administrative payroll records | Detailed industry and geographic employment |
| OEWS | Occupational Employment and Wage Statistics | Bureau of Labor Statistics | Occupational employment and wages | Wage benchmarking by occupation |
| ACS | American Community Survey | U.S. Census Bureau | Demographic and economic data | Local employment and income analysis |
| BED | Business Employment Dynamics | Bureau of Labor Statistics | Business-level job gains and losses | Employment flow and firm dynamics |
| LAUS | Local Area Unemployment Statistics | Bureau of Labor Statistics | Local unemployment measures | State and metro unemployment tracking |

<!--
Version: 1
Date: 2026-02-18
File Name: Employment_Categories_with_Datasets_v1.md

Complete Exact Prompt:

| Category | Definition | Primary Federal Dataset | Notes |
|:---------|:-----------|:------------------------|:------|

Include (at minimum) the following categories:

- Civilian Labor Force
- Employed Persons
- Unemployed Persons
- Not in Labor Force
- Labor Force Participation Rate
- Employment-Population Ratio
- Full-Time Employment
- Part-Time Employment
- Involuntary Part-Time Employment
- Multiple Jobholders
- Self-Employed
- Wage and Salary Workers
- Government Employment (Federal, State, Local)
- Private Sector Employment
- Nonfarm Payroll Employment
- Farm Employment
- Industry Employment (NAICS-based)
- Occupational Employment (SOC-based)
- Union Membership
- Long-Term Unemployment
- Discouraged Workers
- Marginally Attached Workers
- Job Openings
- Hires
- Separations
- Layoffs and Discharges
- Quits
- Average Hourly Earnings
- Average Weekly Hours
- Employment by Educational Attainment
- Employment by Age
- Employment by Gender
- Employment by Race/Ethnicity
- Employment by Geographic Area (State, Metro, County)
- Business Establishments and Employment Counts

For each category:
- Provide a concise definition.
- Identify the primary dataset (e.g., CPS, CES, JOLTS, QCEW, OEWS, ACS).
- Include clarifying notes where appropriate.

---

## Dataset Reference Guide

After the main table, create a second table with this structure:

| Dataset | Full Name | Producing Agency | Primary Coverage | Typical Use |
|:--------|:----------|:-----------------|:-----------------|:------------|

Include (at minimum):

- CPS
- CES
- JOLTS
- QCEW
- OEWS
- ACS
- BED (Business Employment Dynamics)
- LAUS (Local Area Unemployment Statistics)

Provide concise, neutral descriptions and explain the analytical use case for each.

---

Maintain a neutral analytical tone.
Keep the structure clean, consistent, and durable.
Do not cite external sources in the main body.

If external data sources are referenced, include a section titled:

## Sources

List all sources used.

If any sources include links, also include a second section titled:

## Sources and Links

---


Use only raw GitHub-Flavored Markdown pipe tables with alignment rows.
No conversion tools. Do not use any triple backticks, code fences, or fenced blocks.
No ASCII tables. Do not use raw HTML blocks and Pandoc extensions.
Output must be plain Markdown only. Write the .md file as plain text.

If you do a search for facts or data, list all the sources in a section. If there are any sources with links, create a second section showing the sources and the links. If there are nor sources with links do not output that section.

Maintain a neutral analytical tone.
Keep the structure clean, consistent, and durable.

Include the complete exact prompt preserved as entered without truncating the prompt inside an appendix. Wrap the appendix section in a comment block so it does not render in Markdown. 

Before the exact prompt, in the appendix, create a versioning system with an integer version number, date of document creation, and file name with the version number appended to the file name to keep track of documents. If the file version number does not exist for this specific file, start at 1. If you run into a version number in a document, update the version for this file by adding 1, update the date to today's date, and update the file name by appending the new version number to the document. Put the version information only in the hidden appendix.

Create an .MD file with the internal file name to download.
-->





## 
### 

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) --> 
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##

