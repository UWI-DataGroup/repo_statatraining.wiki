#### WEEK 4 (Local Macros, ForValues, ForEach)
You will find all datasets in the dataset repository `data_statatraining`  
  
The dataset used in this session is extracted from a population-based survey of Inter-Personal Violence (IPV) and aggression among adolescents and young adults (15–30 years of age) in three Caribbean countries (Barbados, Jamaica, and Trinidad and Tobago). The full survey includes the reported prevalence of two types of IPV (sexual and physical) and one type of aggression (psychological) experienced by victims and perpetrators. It was completed in 2004, and was the first quantitative Caribbean study utilizing the Revised Conflict Tactics Scales (CTS2) and other behavioral instruments to assess the extent and characteristics of IPV and aggression in the region. It collected information on a range of possible determinants, including education and occupation; family structure and migration patterns; household composition; social support networks; parenting; and psychosocial variables such as perceptions of self-esteem, exclusion, and personal power. 
  
In this session we are using a behaviour scale that asked 64 questions relating to general behaviour, which can be grouped into two broad scales: "behavioural strengths" and "aggressive behaviour". 
  
The dataset is called `dataset04_ipv.dta`, and the variables included are described in the Table below.

___
<details><summary> 

**Dataset 4. IPV survey - behaviour variables**</summary><blockquote>

| Variable | Description |
|----------|----------------------------------------------------------|
| idno | Unique identifier |
| coi | country of interview |
| sex | respondent sex |
| age | Age to nearest year |
| e1 | able to deal with my emotions ? |
| e2 | accept my own mistakes ? |
| e3 | adjust to difficult situations ? |
| e4 | appropriately physically active ? |
| e5 | ask for and accept help when appropriate? |
| e6 | attend school regularly ? |
| e10 | capable of learning ? |
| e11 | carry self in a respectable manner? |
| e12 | communicate well with adults ? |
| e13 | concerned about others and share ? |
| e14 | develop and have a routine ? |
| e15 | do my best in school ? |
| e16 | do my schoolwork independently ? |
| e17 | do good schoolword ? |
| e18 | express pride ? |
| e19 | express feelings when appropriate ? |
| e20 | feel safe when i am in safe surroundings ? |
| e21 | feel loved ? |
| e22 | focused when i am working ? |
| e23 | follow directions ? |
| e24 | friendly ? |
| e25 | get along well with younger children ? |
| e26 | get along well with older children ? |
| e27 | get along with others my own age ? |
| e28 | get along well with adults ? |
| e29 | hang out with my friends ? |
| e30 | happy ? |
| e31 | have appropriate values / proper moral values ? |
| e32 | have good manners, respect others ? |
| e33 | have a sense of humour ? |
| e34 | have a variety of interests ? |
| e35 | have good physical health ? |
| e36 | have a variety of friends ? |
| e37 | have confidence, comfortable with who i am ? |
| e38 | have a positive attitude ? |
| e39 | my head is on straight ? |
| e40 | my behaviour is usually consistent |
| e41 | interested in my history and culture ? |
| e42 | interested in art and music ? |
| e43 | involved in exercise and fitness ? |
| e44 | interested in sports ? |
| e45 | involved in school and social activities ? |
| e46 | loving, appropriately affectionate ? |
| e47 | motivated, hardworking ? |
| e48 | obedient to adult ? |
| e49 | practice good hygiene ? |
| e50 | responsible ? |
| e51 | set appropriate goals ? |
| e52 | socially active with my friends ? |
| e53 | stay away from alcohol ? |
| e54 | successfully separate from my parents when appropriate ? |
| e55 | take leadership roles ? |
| e56 | tolerate/accept difference in others ? |
| e57 | try things on my own ? |
| e58 | accept religious background ? |
| e59 | do my chores ? |
| e60 | have a hobby ? |
| e61 | have good reasoning skills ? |
| e62 | have a steady job ? |
| e63 | get along well with my brothers and sisters ? |
| e64 | stay away from drugs ? |
    
</blockquote></details>
  
___
  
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

