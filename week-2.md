#### WEEK 2 (APPEND and MERGE)
You will find all datasets in the dataset repository `data_statatraining`.
The datasets described various data collected as part of a sickle cell cohort. Patients with sickle cell disease (SS disease), and normal controls (AA controls) were identified at birth from the main maternity hospital in Kingston, Jamaica, between 1973 and 1981. Participants have been followed continuously thereafter, with participants in 2018 now aged between 37 and 45 years of age. This Jamaican Cohort Study is the longest running sickle cell disease cohort in the world.  
  
For this problem, you will use several datasets, collectively known as *DATASET 3*. The datasets are:
  
|DATASET|Dataset description|
|:---|:---|
|`dataset03_static1.dta`|Participant characteristics<br>(1st batch of SS participants and their AA controls)|
|`dataset03_static2.dta`|Participant characteristics<br>(2nd batch of SS participants and their AA controls)|
|`dataset03_static3.dta`|Participant characteristics<br>(3rd batch of SS participants and their AA controls)|
|`dataset03_haem.dta`|Haematological indices for all participants|
|`dataset03_clin.dta`|Clinical event data for all participants|

  
The variables in each dataset are described in the tables at the end of these instructions. 
  
##### INSTRUCTIONS
Using participants defined in the `dataset03_static` datasets provide the following statistics:
1. **Comparing SS participants with AA controls**
- Report average total haemoglobin (`hb`), fetal haemoglobin (`hbf`), and nucleated blood count (`nbc`), separately for SS participants and AA controls,
- For each of the three haematological indices, formally test the difference between genotypes.
2. **Among SS participants only**  
Sickle cell disease is characterised by periods without symptoms (known as the steady state), interspersed with acute and chronic complications. It is important for clinical care that participants with sickle cell disease know the value of their haematological indices during the steady state. This knowledge allows physicians to assess the haematological severity of disease complications.
- Report the average nucleated blood count (`nbc`) at steady state (clinical code `y1`), 
- Report the average nucleated blood count (`nbc`) during the acute chest syndrome (clinical code `r5`), 
- Compare `nbc` at steady state with `nbc` during the acute chest syndrome. 

___  
**DATASET 3. Static Information**  
Filenames:`dataset03_static1.dta``dataset03_static2.dta``dataset03_static3.dta`  
Basic demographic information for participants of the Jamaican Cohort Study with homozygous sickle cell (SS) disease, along with AA controls (2 AA controls for each SS case.
  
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