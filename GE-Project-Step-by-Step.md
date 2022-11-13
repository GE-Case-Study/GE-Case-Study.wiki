
### Table of Contents: 

**[Installation Requirements](#installation-requirements)**<br>
**[Stating The Problem](#stating-the-problem)**<br>
**[Merging GE Dataset](#merging-ge-dataset)**<br>
**[Dataset Variability](#dataset-variability)**<br>
**[Interactive Dashboard](#interactive-dashboard)**<br>
**[Predictive Modeling](#predictive-modeling)**<br>
**[GE Application](#ge-application)**<br>

***


## Installation Requirements:

***Required Packages***

 pycaret <br>
 pandas_profiing <br>

***Required Softwares***

 RStudio <br>
 Tableau <br>
 Jupyter <br>
 Quarto <br>


***
## Stating The Problem 

In the first half of 2018, gas turbines 
belonging to four of our aircraft operators have been 
approaching the end of their remaining useful life (RUL) much 
faster than expected. This unexpected degradation causes 
unplanned outages and requires unscheduled maintenance. The 
result is several days of unplanned downtime for our customers 
and a decreased ability to effectively manage GE inventory.

<br>

## Merging GE Dataset 

 1. Use R/MySQL to merge seven datasets into one, with technically corrected variables and consistency tested data types. 
 2. Create the variable 'distance' using information already provided throughout the different datasets.
     a. Involved using different types of join functions to get the longitude/latitude variables from one dataset onto the final dataset in 
        order to use the haversine method of calculating distance with a destination and departure longitude/latitude. 

<br>

## Dataset Variability

 1. Use Jupyter Notebook to design an automatically created visualization report using *pandas_profiling*. 
 2. Create a scalable depiction of the report embedded into the notebook.

<br>

## Interactive Dashboard 

 1. Produce a Tableau interactive dashboard displaying key takeaways from a surface level perspective of the GE dataset.
 2. Create features in order to explore the merged dataset, filter the results by their customer, change the starting and ending dates for 
    the data, and get detailed insights.

<br>

## Predictive Modeling
 1. Use the software Quarto and package *pycaret* to summarize the overall dataset. 
 2. Setup a regression model and compare different representations of the data based on model accuracy and fitness.
 3. Construct and evaluate the best model to determine how good it is at predicting the variable 'rul'.
 4. Create an embedded app of the evaluated model.

<br>

## GE Application
 1. Turning the predictive model into a permanent app for efficiency and display of case study results for predicting 'rul'.
