#### WEEK 6 (Posting data to an external file)

  
The dataset used in this session is drawn from The Health of the Elderly Study (also known as the SABE study), a cross-sectional survey of health and wellbeing among people born in 1939 or earlier (and so 60 years or older in 1999) from seven urban centres in Latin America and the Caribbean: Buenos Aires, Argentina; Bridgetown, Barbados; Havana, Cuba; Mexico City, Mexico; Montevideo, Uruguay; Santiago, Chile and Sao Paulo, Brazil. SABE has generated a large body of publications, [including articles from Barbados.](https://bmcpublichealth.biomedcentral.com/articles/10.1186/1471-2458-8-127).
    
Our dataset this week is called `dataset06_sabehealth.dta`, and the variables included are described in the Table below.

___
<details><summary> 

**Dataset 6. SABE survey of the elderly - self-reported health**</summary><blockquote>

| Variable | Description | Variable Codes|
|----------|--------------------------------------------------------|-----|
| ID | Unique participant identifier |  |
| CITY | Participating City | 1=Argentina<br>2=Barbados<br>3=Brazil<br>4=Chile<br>5=Cuba<br>6=Mexico<br>7=Uruguay|
| SEX | Participant sex |1=Women <br> 2=Men   |
| C01 | HOW IS YOUR HEALTH? |1=Excellent<br>2=Very Good<br>3=Good<br>4=Fair<br>5=Bad  |
| C02 | HOW IS YOUR HEALTH, COMPARED TO YEAR AGO? | 1=Better<br>2=Same<br>3=Worse |
| C03 | HOW IS YOUR HEALTH, COMPARED TO OTHERS YOUR AGE? |1=Better<br>2=Same<br>3=Worse   |
| C04 | EVER BEEN TOLD YOU HAVE HIGH BLOOD PRESSURE? |1=Yes<br>2=No  |
| C05 | EVER BEEN TOLD YOU HAVE DIABETES OR HIGH BLOOD SUGAR? | 1=Yes<br>2=No |
| C06 | HAVE YOU EVER BEEN TOLD YOU HAVE CANCER OR A MALIGNANT TUMOR? |1=Yes<br>2=No  |
| C07 | HAVE YOU EVER BEEN TOLD YOU HAVE LUNG DISEASE? |1=Yes<br>2=No  |
| C08 | HAVE YOU EVER BEEN TOLD YOU HAD HEART ATTACK? |1=Yes<br>2=No  |
| C09 | HAVE YOU EVER BEEN TOLD YOU HAD A STROKE? |1=Yes<br>2=No  |
| C10 | HAVE YOU EVER BEEN TOLD YOU HAVE ARTHRITIS? |1=Yes<br>2=No  |
| C11 | HAVE YOU FALLEN IN LAST 12 MONTHS? |1=Yes<br>2=No  |
| C13A | HAVE YOU HAD: CHEST PAIN? |1=Yes<br>2=No  |
| C13B | HAVE YOU HAD: PERSISTENT SWELLING? |1=Yes<br>2=No  |
| C13C | HAVE YOU HAD: SHORTNESS OF BREATH WHILE AWAKE? |1=Yes<br>2=No  |
| C13D | HAVE YOU HAD: PERSISTENT DIZZINESS? |1=Yes<br>2=No  |
| C13E | HAVE YOU HAD: BACK PAIN OR PROBLEMS? |1=Yes<br>2=No  |
| C13F | HAVE YOU HAD: PERSISTENT HEADACHES? |1=Yes<br>2=No  |
| C13G | HAVE YOU HAD: SEVERE FATIGUE OR TIREDNESS? |1=Yes<br>2=No  |
| C13H | HAVE YOU HAD: PERSISTENT WHEEZING COUGH OR BRING UP PHLEGM? |1=Yes<br>2=No  |
| C13I | HAVE YOU HAD: PROBLEMS WITH YOUR THE JOINTS? |1=Yes<br>2=No  |
| C13J | HAVE YOU HAD: PERSISTENT NAUSEA AND VOMITING? |1=Yes<br>2=No  |
| C13K | HAVE YOU HAD: PERSISTENT THIRST, EXCESSIVE SWEATING? |1=Yes<br>2=No  |
| C15 | DO YOU USE A HEARING AID? |1=Yes<br>2=No  |
| C16 | ARE YOU MISSING ANY TEETH? |1=Yes a few<br>2=Yes some<br>3=Yes the majority<br>4=No  |
| C22A | COMPLETE MEALS A DAY? |1=One meal<br> 2=Two meals<br>3=three or more meals  |
| C22B | EAT MILK AND CHEESE? |1=Yes<br>2=No  |
| C22C | EAT EGGS, PEAS, BEANS? |1=Yes<br>2=No  |
| C22D | EAT MEAT, FISH, OR POULTRY? |1=Yes<br>2=No  |
| C22E | EAT FRUIT OR VEGETABLES? |1=Yes<br>2=No  |
| C22F | EATING LESS DUE TO DIGESTIVE PROBLEMS? |1=Yes<br>2=No  |
| C22G | HOW MANY GLASSES OF LIQUID DO YOU DRINK A DAY? |1=Less than 3 glasses<br>2=from 3 to 5 glasses<br>3=More than 5 glasses  |
| C22H | HAVE YOU LOST WEIGHT,WITHOUT DIETING? |1=Between 1 and 3kgs<br>2=More than 3kgs<br>3=No  |
| C22I | ARE YOU WELL NOURISHED? |1=Yes<br>2=No  |
    
</blockquote></details>
  
___
  
##### INSTRUCTIONS

1. Using *DATASET 6* (`dataset06_sabehealth.dta`),     
  
    - **Two-way tabulations of health and gender.** Using the variable `SEX`, for each categorical variable that reports an aspect of health or nutrition, perform a 2-way tabulation and chi-squared test (`sex` by `health measure`) in Stata. You should end up with 33 two-way tables and chi-squared tests.
  
    - **Export a dataset of chi-squared results (`Dataset A`).** Using Stata's `postfile` command, export THREE variables to a new dataset: 
        - question name used in the tabulation, 
        - the resulting chi-squared value, 
        - and the resulting p-value.  
  
        These variables should be extracted from the chi-squared tests you have just performed. The resulting dataset should look something like this:

        <details><summary> 
      
        *Exported Dataset A should look like this* </summary><blockquote>

        ![Dataset A](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week06_datasetA.jpg)
  
        </blockquote></details>
  
    - **Export a second dataset of chi-squared results.** Again using Stata's `postfile` command, now perform chi-squared tests of SEX by each health/nutrition variable **for each country*. Export FOUR variables to a new dataset: 
        - country, 
        - question, 
        - chi-squared value, 
        - p-value.  
  
         The resulting dataset should look something like this:

        <details><summary> 
      
        *Exported Dataset B should look like this* </summary><blockquote>

        ![Dataset A](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week06_datasetB.jpg)
  
        </blockquote></details>


___
<details><summary> 

**Coding Hints** </summary><blockquote>

<details><summary> 

**#delimit**</summary><blockquote>

The #delimit command resets the character that marks the end of a command. It can be used only in do-files or ado-files. You can use `#delimit` to change your end-of-line character to a semi-colon, or a colon, or some other character. To change the end-of-line character to a semi-colon you would type:
  
> #delimit ;
  
Then to change back to the "return-key" (or carriage-return as it used to be called), you would type:

> #delimit cr
  
This can be useful for writing long commands that need to run over several lines in your editor.
  
</blockquote></details>

</blockquote></details>
