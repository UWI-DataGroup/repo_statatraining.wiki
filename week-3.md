#### WEEK 3 (_n, _N, and subscripting)
You will find all datasets in the dataset repository `data_statatraining`  
  
Stata has two built-in variables called _n and _N. _n is Stata notation for the current observation number. _n is 1 in the first observation, 2 in the second, 3 in the third, and so on.

_N is Stata notation for the total number of observations. In this session, we're going to explore how _n and _N work.

For this session, we're going to input two datasets directly into our `.do` file. Check out `help input` for details on entering data directly into your `.do` file. You can cut and paste the following code:

___
**Dataset 1**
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
~~~
   
**Dataset 2**
~~~
input id score
117 72.1 
204 84.2 
311 76.6 
289 89.3 
141 82.7 
277 90.0 
465 85.2 
289 88.3
182 84.5
167 120.2
183 34.4
205 87.9
204 88.1
345 55.2
673 55.1
56 43.8
87 578.8
64 89.5
465 86.2 
276 88.3
189 84.6
164 126.4
182 324.4
205 89.9
234 88.1
36 55.2
683 45.1
45 433.8
23 28.8
64 89.5
end
~~~
 
**Dataset 3**
~~~
input id score x1 x2 y1 y2 z1 z2  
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
    
**Dataset 4**
~~~
input year population mrate
1990	   34 237.274	234
1991	   34 687.425	245
1992	   35 131.662	243
1993	   35 569.279	254
1994	   35 999.964	256
1995	   36 423.237	249
1996	   36 838.907	278
1997	   37 246.271	265
1998	   37 643.880	252
1999	   38 030.111	270
2000	   38 403.986	243
2001	   38 765.019	225
2002	   39 114.069	234
2003	   39 453.535	232
2004	   39 786.576	221
2005	   40 115.790	216
2006	   40 441.529	224
2007	   40 763.754	211
2008	   41 083.981	213
2009	   41 403.983	201
2010	   41 724.731	213
2011	   42 047.196	190
2012	   42 370.627	201
2013	   42 691.676	194
2014	   43 005.785	187
2015	   43 309.611	190
2016	   43 601.839	188
2017	   43 883.319	189
2018	   44 155.323	179
end  
~~~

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






