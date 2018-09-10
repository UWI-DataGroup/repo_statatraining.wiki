#### WEEK 5 (Publication quality graphics 1)
#### Core elements and layers for building graphics
You will find all datasets in the dataset repository `data_statatraining`  
  
The dataset used in this session is drawn from analyses performed as part of work on inequalities in health outcomes between countries in Latin America and the Caribbean. We are going to create a graphic produced for the 2016 publication titled *"Trends in Longevity in the Americas: Disparities in Life Expectancy in Women and Men, 1965-2010"* [available for download at PlosOne](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0129778).
  
We are going to build the graphic in 7-steps, introducing progressively more formatting at each step. 
  
The dataset is called `dataset05_healthdisparity.dta`, and the variables included are described in the Table below.

___
<details><summary> 

**Dataset 5. Health Disparities - several disparity measures**</summary><blockquote>

| Variable | Description |
|----------|--------------------------------------------------------|
| measure | Disparity measure |
|  | 1 = mean log deviation |
|  | 2 = theil index |
|  | 3 = standardized theil index |
| type | Geographical sub-region |
|  | 15 = Caribbean |
|  | 16 = Central America |
|  | 17 = South America |
| year | 5-year time period (from 1965-69 to 2005-09) |
| _le | Disparity value associated with country-level Life Expectancy |
    
</blockquote></details>
  
___
  
##### INSTRUCTIONS

1. Using *DATASET 5* (`dataset05_healthdisparity.dta`), re-create the following graphs. Each graph plots values for the Standardized Theil index (STI) on the y-axis `measure = 3`against time period on the x-axis `year`.<br/>
    
    (A) Figure 1. Create a line graph of STI by year for the Caribbean sub-region
    <details><summary> 
  
    **Figure 1** </summary><blockquote>

    ![Figure 1](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure1.svg)
  
    </blockquote></details>
  
    (B) Figure 2. Add a line for Central America to the same graphic.
    <details><summary> 
  
    **Figure 2** </summary><blockquote>

    ![Figure 2](https://github.com/UWI-DataGroup/repo_statatraining/blob/master/week05_figure2.svg)
  
    </blockquote></details>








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
