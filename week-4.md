#### WEEK 4 (Local Macros, ForValues, ForEach)
You will find all datasets in the dataset repository `data_statatraining`  

##### INSTRUCTIONS

1. Using *DATASET 1* (`dataset01_meteorology.dta`), do the following:<br/>
  - XX

2. Using *DATASET 2* (`dataset02_asthma.dta`), do the following:<br/>
  - XX
___  
**DATASET 1**  
Filename:`dataset01_meteorology.dta`  
XX  
  
**The variables are**  

|Variable description|Variable name|
|---|---|
|Average Temperature |`measure = 1`|


___
<details><summary> 

**Coding Hints** </summary><blockquote>

<details><summary> 

The `collapse` command</summary><blockquote>

The `collapse` command summarises your quantitative variables. It creates a new reduced-size dataset, so remember to contain your `collapse` code in a `preserve-restore` block if you want to return to the original dataset.

During each `collapse`, you can summarize data in many ways. Different types of data need different summaries and they can generally be accommodated in a single `collapse` command. Check out `help collapse` for details.  
</blockquote></details>

<details><summary> 

Working with dates</summary><blockquote>

We'll deal with dates in a later workshop. In this first session you are asked - using **dataset 1** - to create summaries by week, by month, and by quarter. But in this dataset you only have exact date. Check out the functions week(), ym() and quarter() to help create new time variables. Look at the new time variables. Think about how to format these variables to create meaningful date labels...
</blockquote></details>



</blockquote></details>

