#### WEEK 3 (_n, _N, and subscripting)
You will find all datasets in the dataset repository `data_statatraining`  
  
Stata has two built-in variables called _n and _N. _n is Stata notation for the current observation number. _n is 1 in the first observation, 2 in the second, 3 in the third, and so on.

_N is Stata notation for the total number of observations. In this session, we're going to explore how _n and _N work.

For this session, we're going to input two datasets directly into our `.do` file. Check out `help input` for details on entering data directly into your `.do` file. You can cut and paste the following code:


___
<details><summary> 

**Dataset 1.** Exam score among three groups of students</summary><blockquote>

~~~
input score group
72 1  
84 2   
76 1  
89 3  
82 2  
90 1  
85 1 
72 2
56 3
57 3
20 2
24 1
59 3 
end
~~~

</blockquote></details>

 ___
<details><summary> 

**Dataset 2.** ID number and weight</summary><blockquote>
~~~
input id score
117 72.1 
204 84.2 
311 76.6 
289 79.3 
141 82.7 
277 60.0 
465 66.2
289 78.3
182 84.5
167 78.2
183 54.4
205 67.9
204 68.1
345 55.2
673 55.1
56 53.8
87 68.8
64 69.5
465 66.2 
276 58.3
189 84.6
164 96.4
182 84.5
205 89.9
234 88.1
36 55.2
683 45.1
45 93.8
23 58.8
64 89.5
end
~~~

</blockquote></details>
 
 ___
<details><summary> 

**Dataset 3.** ID number, final marks, and six mid-term marks</summary><blockquote>
~~~
input id score m1 m2 m3 m4 m5 m6  
117 72 3 16 42 7 59 61  
204 84 6 12 44 9 51 66  
141 82 2 17 41 5 56 61  
311 76 9 14 46 1 58 62  
289 89 4 13 48 3 55 68  
141 82 2 17 41 5 56 61  
277 90 3 12 44 6 52 65  
465 85 5 19 43 2 54 64  
289 88 7 18 45 4 58 69  
182 84 1 11 47 7 52 61  
142 90 4 13 43 4 51 65  
145 89 5 13 43 4 51 65  
289 88 7 18 56 6 54 69  
end  
~~~

</blockquote></details>
    
 ___
<details><summary> 

**Dataset 4.** Population and mortality rate</summary><blockquote>
~~~
input year population mrate
1990	   34237274	234
1991	   34687425	245
1992	   35131662	243
1993	   35569279	254
1994	   35999964	256
1995	   36423237	249
1996	   36838907	278
1997	   37246271	265
1998	   37643880	252
1999	   38030111	270
2000	   38403986	243
2001	   38765019	225
2002	   39114069	234
2003	   39453535	232
2004	   39786576	221
2005	   40115790	216
2006	   40441529	224
2007	   40763754	211
2008	   41083981	213
2009	   41403983	201
2010	   41724731	213
2011	   42047196	190
2012	   42370627	201
2013	   42691676	194
2014	   43005785	187
2015	   43309611	190
2016	   43601839	188
2017	   43883319	189
2018	   44155323	179
end  
~~~

</blockquote></details>

___

##### INSTRUCTIONS
1. Using *DATASET 1*, do the following:<br/>
  - Keeping the data entry order, generate a unique identifier for this dataset.
  - Create a second indicator, representing scores from highest to lowest
  - Generate a new variable (called `ntot`) containing the total number of observations
  - Create two more variables. 
    - The first is an indicator, representing highest to lowest score *in each group*
    - The second is a variable containing the number of observations *in each group*
  
2. Using *DATASET 2*, do the following:<br/>
  - `list` any duplicate records in this dataset (*Hint:* make use of `_n`)
  - Create a new variable called `dup`, with the following categories:
    - `dup = 0` No duplicates 
    - `dup = 1` Duplicate and score different 
    - `dup = 2` Duplicate and score the same 
  
3. Using *DATASET 3*, do the following:<br/>
  - `list` any duplicate records in this dataset (*Hint:* make use of `_N`)

4. Using *DATASET 4*, do the following:<br/>
  - Calculate the difference between the population in each year and the population 5-years before
  - Calculate a 3-year rolling average mortality rate
  - calculate a 5-year rolling average mortality rate






