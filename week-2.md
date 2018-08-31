#### WEEK 2 (APPEND and MERGE)
You will find all datasets in the dataset repository `data_statatraining`  
  
For this problem, you will use several datasets, collectively known as *DATASET 3*. The datasets are:
- dataset03_static1.dta
- dataset03_static2.dta
- dataset03_static3.dta
- dataset03_haem.dta
- dataset03_clin.dta
Each dataset is described in full in the tables below. 
  
##### INSTRUCTIONS
1. Using *DATASET 1* (`dataset01_meteorology.dta`), do the following:<br/>
  - Produce a summary tabulate and summary graph of rainfall totals between 2000 and 2013,
      summarizing the time into quarter-years (2000q1, 2000q2, and so on)
  - Produce a summary tabulate and summary graph of rainfall totals between 2000 and 2013,
      summarizing the time into month-years (2000m1, 2000m2, and so on)
  - Produce a summary tabulate and summary graph of rainfall totals between 2000 and 2013,
      summarizing the time into week-years (2000w1, 2000w2, and so on)

2. Using *DATASET 2* (`dataset02_asthma.dta`), do the following:<br/>
  - Tabulate the number of annual paediatric events along with an annual summary of dust levels
  - tabulate the number of annual paediatric events BY SEX, along with an annual summary of
      dust and rainfall
  - Graph the variation in admissions across the week (Sunday to Saturday)

___  
**DATASET 1**  
Filename:`dataset01_meteorology.dta`  
Barbados daily meteorology data in long format (2000 - 2013)  
We have daily environmental conditions for Barbados (from Grantley Adams International Airport)  
  
**The variables are**  

|Variable description|Variable name|
|---|---|
|Average Temperature |`measure = 1`|
|Maximum temperature |`measure = 2`|
|Minimum temperature |`measure = 3`|
|Relative humidity   |`measure = 4`|
|Rainfall            |`measure = 5`|
|Year of measurement (2000 - 2013)|`yom`|
|Month of measurement (1-12)|`mon`|
|Day of month of measurement (1 to max 31)|`dom`|
|Value of meteorological measurement|`value`|
|Date of meteorological measurement|`dov`|  
___

**DATASET 2**  