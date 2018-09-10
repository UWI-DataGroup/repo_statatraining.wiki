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
