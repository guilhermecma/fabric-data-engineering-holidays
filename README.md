# Fabric Data Engineering: Public Holidays

Medallion architecture (Bronze / Silver / Gold) built in Microsoft Fabric with PySpark, ending in a Power BI report.

## Architecture
- *Bronze* (LakeHouse_bronzelayer): raw Public Holidays sample data, loaded as is.
- *Silver* (LakeHouse_silverlayer): cleaned table publicholidays_clean (types, nulls, duplicates).
- *Gold* (LakeHouse_goldlayer): business-ready Delta tables holidays_by_country_year and holidays_by_month.
- *Semantic model + report*: Power BI report with holidays per country and a year slicer.

## Tools
Microsoft Fabric, PySpark, Delta Lake, SQL, Power BI.

## Files
- Notebook_1.ipynb: the PySpark transformations from Bronze to Gold.

## What I learned
- Lakehouse = data lake storage plus warehouse features through Delta tables.
- Why layers: replayable raw data, unified and cleaned data, and shaped data for reporting.

## Next steps
- Add a scheduled pipeline for incremental loads.
- Add data quality checks.
