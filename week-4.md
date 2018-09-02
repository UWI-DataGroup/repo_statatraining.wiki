#### WEEK 4 (Local Macros, ForValues, ForEach)
You will find all datasets in the dataset repository `data_statatraining`  
  
The dataset used in this session is extracted from a population-based survey of Inter-Personal Violence (IPV) and aggression among adolescents and young adults (15–30 years of age) in three Caribbean countries (Barbados, Jamaica, and Trinidad and Tobago). The full survey includes the reported prevalence of two types of IPV (sexual and physical) and one type of aggression (psychological) experienced by victims and perpetrators. It was completed in 2004, and was the first quantitative Caribbean study utilizing the Revised Conflict Tactics Scales (CTS2) and other behavioral instruments to assess the extent and characteristics of IPV and aggression in the region. It collected information on a range of possible determinants, including education and occupation; family structure and migration patterns; household composition; social support networks; parenting; and psychosocial variables such as perceptions of self-esteem, exclusion, and personal power. 
  
In this session we are using a behaviour scale that asked 46 questions relating to general behaviour, which can be grouped into two broad scales: 31 questions on "behavioural strengths" (`eb1-eb31`) and 15 questions on "aggressive behaviour" (`ec1-ec15`). 
  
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
  - Rename each variable from e1, e2, e3, etc to behaviour01, behaviour02, behaviour03, etc
  - 

2. Using *DATASET 4* (`dataset02_asthma.dta`), do the following:<br/>
  - XX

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

