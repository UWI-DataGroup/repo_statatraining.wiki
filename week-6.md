#### WEEK 6 (Posting data to an external file)
#### Core elements and layers for building graphics

  
The dataset used in this session is drawn from The Health of the Elderly Study (also known as the SABE study), a cross-sectional survey of health and wellbeing among people born in 1939 or earlier (and so 60 years or older in 1999) from seven urban centres in Latin America and the Caribbean: Buenos Aires, Argentina; Bridgetown, Barbados; Havana, Cuba; Mexico City, Mexico; Montevideo, Uruguay; Santiago, Chile and Sao Paulo, Brazil. SABE has generated a large body of publications, [including articles from Barbados.](https://bmcpublichealth.biomedcentral.com/articles/10.1186/1471-2458-8-127).
    
Our dataset this week is called `dataset06_sabehealth.dta`, and the variables included are described in the Table below.

___
<details><summary> 

**Dataset 6. SABE survey of the elderly - self-reported health**</summary><blockquote>

| Variable | Description | Variable Codes|
|----------|--------------------------------------------------------|-----|
| ID | Unique participant identifier |  |
| CITY | Participating City | 1=Argentina </br> 2=Brazil |
| SEX | Participant sex 1=women 2=men |  |
| C01 | HOW IS YOUR HEALTH? |  |
| C02 | HOW IS YOUR HEALTH, COMPARED TO YEAR AGO? |  |
| C03 | HOW IS YOUR HEALTH, COMPARED TO OTHERS YOUR AGE? |  |
| C04 | EVER BEEN TOLD YOU HAVE HIGH BLOOD PRESSURE? |  |
| C05 | EVER BEEN TOLD YOU HAVE DIABETES OR HIGH BLOOD SUGAR? |  |
| C06 | HAVE YOU EVER BEEN TOLD YOU HAVE CANCER OR A MALIGNANT TUMOR? |  |
| C07 | HAVE YOU EVER BEEN TOLD YOU HAVE LUNG DISEASE? |  |
| C08 | HAVE YOU EVER BEEN TOLD YOU HAD HEART ATTACK? |  |
| C09 | HAVE YOU EVER BEEN TOLD YOU HAD A STROKE? |  |
| C10 | HAVE YOU EVER BEEN TOLD YOU HAVE ARTHRITIS? |  |
| C11 | HAVE YOU FALLEN IN LAST 12 MONTHS? |  |
| C13A | HAVE YOU HAD: CHEST PAIN? |  |
| C13B | HAVE YOU HAD: PERSISTENT SWELLING? |  |
| C13C | HAVE YOU HAD: SHORTNESS OF BREATH WHILE AWAKE? |  |
| C13D | HAVE YOU HAD: PERSISTENT DIZZINESS? |  |
| C13E | HAVE YOU HAD: BACK PAIN OR PROBLEMS? |  |
| C13F | HAVE YOU HAD: PERSISTENT HEADACHES? |  |
| C13G | HAVE YOU HAD: SEVERE FATIGUE OR TIREDNESS? |  |
| C13H | HAVE YOU HAD: PERSISTENT WHEEZING COUGH OR BRING UP PHLEGM? |  |
| C13I | HAVE YOU HAD: PROBLEMS WITH YOUR THE JOINTS? |  |
| C13J | HAVE YOU HAD: PERSISTENT NAUSEA AND VOMITING? |  |
| C13K | HAVE YOU HAD: PERSISTENT THIRST, EXCESSIVE SWEATING? |  |
| C15 | DO YOU USE A HEARING AID? |  |
| C16 | ARE YOU MISSING ANY TEETH? |  |
| C22A | COMPLETE MEALS A DAY? |  |
| C22B | EAT MILK AND CHEESE? |  |
| C22C | EAT EGGS, PEAS, BEANS? |  |
| C22D | EAT MEAT, FISH, OR POULTRY? |  |
| C22E | EAT FRUIT OR VEGETABLES? |  |
| C22F | EATING LESS DUE TO DIGESTIVE PROBLEMS? |  |
| C22G | HOW MANY GLASSES OF LIQUID DO YOU DRINK A DAY? |  |
| C22H | HAVE YOU LOST WEIGHT,WITHOUT DIETING? |  |
| C22I | ARE YOU WELL NOURISHED? |  |
    
</blockquote></details>
  
___
  
##### INSTRUCTIONS

1. Using *DATASET 5* (`dataset05_healthdisparity.dta`), re-create the following graphs. Each graph plots values for the Standardized Theil index (STI) on the y-axis `measure = 3`against time period on the x-axis `year`.<br/>
    
    - **Create Figure 1**. Create a line graph of STI by year for the Caribbean sub-region
        <details><summary> 
      
        *Figure 1 should look like this* </summary><blockquote>

        ![Figure 1](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure1.svg)
  
        </blockquote></details>
  
    - **Create Figure 2**. Add a line for Central America to the same graphic.
        <details><summary> 
  
        *Figure 2 should look like this* </summary><blockquote>

        ![Figure 2](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure2.svg)

        </blockquote></details>

    - **Create Figure 3**. Now add a line for South America. Add commenting in your graph, and (for added readability) allow your graphics code for Figure 3 to run over several lines of text.

        <details><summary> 
  
        *Figure 3 should look like this* </summary><blockquote>

        ![Figure 3](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure3.svg)

        </blockquote></details>

    - **Create Figure 4**. Now format the X and Y axes.

        <details><summary> 
  
        *Figure 4 should look like this* </summary><blockquote>

        ![Figure 4](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure4.svg)

        </blockquote></details>

    - **Create Figure 5**. Now format the legend.

        <details><summary> 
  
        *Figure 5 should look like this* </summary><blockquote>

        ![Figure 5](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure5.svg)

        </blockquote></details>

    - **Create Figure 6**. Now format the graph-region `graphregion()` and the plot-region `plotregion()` .

        <details><summary> 
  
        *Figure 6 should look like this* </summary><blockquote>

        ![Figure 6](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure6.svg)

        </blockquote></details>

    - **Create Figure 7**. Now format the graph lines. Finish the formatting by tweaking the size of the label and axes text.

        <details><summary> 
  
        *Figure 7 should look like this* </summary><blockquote>

        ![Figure 7](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure7.svg)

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
