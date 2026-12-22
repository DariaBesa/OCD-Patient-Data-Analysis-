# OCD-Patient-Data-Analysis-
SQL and Excel analysis of 1,500 synthetic healthcare records, exploring symptom categories and severity trends.

**Note: all records are synthetic. The project demonstrates analysis methods and does not describe real patient data

## Question
Which symptom categories are most common, and how does severity differ?

## Tools
MySQL, Excel

## Data Cleaning
- Converted text dates to date values with STR_TO_DATE
- Corrected column types with ALTER TABLE

## Key Insights
- Harm related was the most common obsession type, with 333 of 1,500 records
- Average severity ranged from Hoarding being the highest 21.01 to Religious being the lowest with 19.23

## Screenshots of Charts
![Patients by Obsession Type](obsession.png)
![Severity by Obsession Type](severity obsession.png)
![Patients by Compulsion Type](compulsion.png)
