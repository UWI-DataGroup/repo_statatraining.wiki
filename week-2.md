#### WEEK 2 (APPEND and MERGE)
You will find all datasets in the dataset repository `data_statatraining`. For ***coding hints***, scroll to the end of these Instructions.
    
The datasets include data collected from the Jamaican sickle cell cohort (JCS). Patients with sickle cell disease (SS disease), and normal controls (AA controls) were identified at birth from the main maternity hospital in Kingston, Jamaica, between 1973 and 1981. Participants have been followed continuously, with participants in 2018 now aged between 37 and 45 years of age. The JCS is the longest running sickle cell disease cohort in the world.  
  
Sickle cell disease is characterised by periods without symptoms (known as the steady state), interspersed with acute and chronic complications. It is important for clinical care that participants with sickle cell disease know the value of their haematological indices during the steady state. This knowledge allows physicians to assess the haematological severity of disease complications.
  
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
1. **Data Preparation**
- Join all the datasets into a single JCS dataset
- Describe what records were dropped whilst joining datasets, and why
- Record the number of participants, and the number of observations,
- Record the average number of haematological measurements per participants
- Record the average number of clinical visits per person

Using participants defined in the `dataset03_static` datasets provide the following statistics
2. **Among SS participants only**  
- Report the average nucleated blood count (`nbc`) at steady state (clinical code `y1`), 
- Report the average nucleated blood count (`nbc`) during the acute chest syndrome (clinical code `r5`), 
- Compare `nbc` at steady state with `nbc` during the acute chest syndrome. 

___  
**DATASET 3. Static Information**  
Filenames:`dataset03_static1.dta` `dataset03_static2.dta` `dataset03_static3.dta`  
Basic demographic information for participants of the Jamaican Cohort Study with homozygous sickle cell (SS) disease, along with AA controls (two AA controls for each SS case). Single row of data per participant.
  
**The variables are**  
  
|Variable description|Variable name|
|---|---|
|Participant unique identifier|`pid`|
|Cohort group identifier. Links each SS case with two AA controls|`cid`|
|Participant gender|`sex`|
|Participant genotype (SS or AA)|`geno`|
|Current participant status (Alive, Emigrated, Dead)|`status`|
|Alpha-thalassaemia status (11, 21, 22)|`athal`|
___

**DATASET 3. Haematological Information**  
Filenames:`dataset03_haem.dta`    
Haematological measurements for participants of the Jamaican Cohort Study with homozygous sickle cell (SS) disease, along with AA controls (two AA controls for each SS case). Multiple measurements per participant over time.
  
**The variables are**  
  
|Variable description|Variable name|
|---|---|
|Participant unique identifier|`pid`|
|Cohort group identifier. Links each SS case with two AA controls|`cid`|
|Date of haematological measurement|`dov`|
|Age at haematological measurement (in years)|`agey`|
|Total haemoglobin (g/dL)|`hb`|
|Fetal haemoglobin (%)|`hbf`|
|Nucleated blood count (x109)|`nbc`|
___
  
**DATASET 3. Clinical Information**  
Filenames:`dataset03_clin.dta`    
Among SS participants, clinic visits for check up when in steady state (clinical code `y1`) or during a severe complication known as the acute chest syndrome (clinical code `r5`). 
  
**The variables are**  
  
|Variable description|Variable name|
|---|---|
|Participant unique identifier|`pid`|
|Cohort group identifier. Links each SS case with two AA controls|`cid`|
|Date of clinic visit|`dov`|
|Age at clinic visit (in years)|`agey`|
|Type of visit (Routine `r`, or Sick `s`)|`tov`|
|Clinical event (`y1` or `r5`)|`c`|

___
<details><summary> 

**Coding Hints** </summary><blockquote>

<details><summary> 

The `merge` command</summary><blockquote>

Each time you run the `merge` command in Stata, a new variable, called `_merge` is created. This new variable is key to understanding the success of your merge. When dealing with multiple merges, consider saving each `_merge` to a new variable. 
  
Merge can be used to combine cross-sectional data (1-to-1) or longitudinal data (1-to-many). Be careful to specify the `merge` command correctly to cope with any longitudinal data structures.  
</blockquote></details>

<details><summary> 

Summarising longitudinal data</summary><blockquote>

You could use the `summarize` command. But there is an easier way. Look up `xt` for details. 
</blockquote></details>
</blockquote></details>

  