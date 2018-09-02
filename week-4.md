#### WEEK 4 (Local Macros, ForValues, ForEach)
You will find all datasets in the dataset repository `data_statatraining`  
  
The dataset used in this session is extracted from a population-based survey of Inter-Personal Violence (IPV) and aggression among adolescents and young adults (15–30 years of age) in three Caribbean countries (Barbados, Jamaica, and Trinidad and Tobago). The full survey includes the reported prevalence of two types of IPV (sexual and physical) and one type of aggression (psychological) experienced by victims and perpetrators. It was completed in 2004, and was the first quantitative Caribbean study utilizing the Revised Conflict Tactics Scales (CTS2) and other behavioral instruments to assess the extent and characteristics of IPV and aggression in the region. It collected information on a range of possible determinants, including education and occupation; family structure and migration patterns; household composition; social support networks; parenting; and psychosocial variables such as perceptions of self-esteem, exclusion, and personal power. 
  
In this session we are using a behaviour scale that asked 46 questions relating to general behaviour, which can be grouped into two broad scales: 31 questions on "behavioural strengths" (`eb1-eb31`) and 15 questions on "aggressive behaviour" (`ec1-ec15`). 
  
We want to perform a few operations using `forvalue` and `foreach` loops.
    
The dataset is called `dataset04_ipv.dta`, and the variables included are described in the Table below.

___
<details><summary> 

**Dataset 4. IPV survey - behaviour variables**</summary><blockquote>

| Variable | Description |
|----------|--------------------------------------------------------|
| idno | Unique identifier |
| coi | country of interview |
| sex | respondent sex |
| agey | Age to nearest year |
| eb1 | able to read social cues ? |
| eb2 | accept consequences for your actions ? |
| eb3 | appropriate social skills ? |
| eb4 | behaviour usually consistent in different situations ? |
| eb5 | creative ? |
| eb6 | communicate well ? |
| eb7 | feel loved ? |
| eb8 | feel safe when in safe surroundings ? |
| eb9 | focused when working ? |
| eb10 | have a variety of interests ? |
| eb11 | friendly ? |
| eb12 | have a positive attitude ? |
| eb13 | have a variety of friends ? |
| eb14 | have confidence, comfortable with who you are ? |
| eb15 | have good physical health ? |
| eb16 | have good problem solving skills ? |
| eb17 | have healthy competitiveness ? |
| eb18 | interested in your history and culture ? |
| eb19 | involved in exercise and fitness ? |
| eb20 | involved in the arts ? |
| eb21 | loving, appropriately affectionate ? |
| eb22 | make appropriate choices ? |
| eb23 | mediate or solve conflicts with others ? |
| eb24 | motivated, hard working ? |
| eb25 | practice good hygiene ? |
| eb26 | responsible ? |
| eb27 | set appropriate goals ? |
| eb28 | socially active with friends ? |
| eb29 | take leadership role when appropriate ? |
| eb30 | tolerate/accept differences in others ? |
| eb31 | work well with others ? |
| ec1 | agitated or easily worked up ? |
| ec2 | angry / upset ? |
| ec3 | attack family members / assault others ? |
| ec4 | boisterous / loud / raucous ? |
| ec5 | carrying / brandishing knife / other weapons ? |
| ec6 | destroying others' things / destructive ? |
| ec7 | disruptive / annoying or provoking others ? |
| ec8 | gossiping / broadcasting ? |
| ec9 | having urges to beat, injure or harm someone ? |
| ec10 | people believe you are uncooperative ? |
| ec11 | set fires / arson ? |
| ec12 | stubborn behavious ? |
| ec13 | throwing stones or other objects ? |
| ec14 | throwing stones or other objects at people ? |
| ec15 | violent, aggressive behaviour ? |
    
</blockquote></details>
  
___
  
##### INSTRUCTIONS

1. Using *DATASET 4* (`dataset04_ipv.dta`), do the following:<br/>
  - Rename variables eb1, eb2, eb3, etc to strength01, strength02, strength03, etc
  - Rename variables ec1, ec2, ec3, etc to aggress01, aggress02, aggress03, etc
  - Label the three categories for all behavioural variables:
    - 0 = not true at all
    - 1 = somewhat true
    - 2 = very true 

2. Using *DATASET 4* (`dataset04_ipv.dta`), do the following:<br/>
  - Using a `foreach` loop, tabulate `coi`, `sex`, and `agey`
  - Using a `foreach` loop, provide a twoway tabulation of age and sex for each country
  - Using `forvalue` loops Save SIX new datasets, for each country-sex grouping
    - Include a suitable dataset label for each saved dataset 

___
<details><summary> 

**Coding Hints** </summary><blockquote>


**Using `forvalues` and `foreach`**  
`foreach` and `forvalues` rely heavily on local macros. A local macro in Stata might look something like this:

>`local` var education coi sex age

This allows the variable `var` to take on each of the listed values, 1 at a time. For example, the code below allows us to tabulate each of the FOUR variables above, using the local macro `var`.

>`local` var education coi sex age  
>`tab1` continuous  
>`codebook` continuous  
>`summarize` continuous 
  
We'll use local macros every time we construct a `forvalues` or `foreach` loop.
  
</blockquote></details>

