
# Summary
# Dataset: County Business Patterns, NAICS –623220,622210,621420
|Variable| Value	|
|----------|----------------|
|Data Set Characteristics | Multivariate| 
|Number of Instances|27,963| 
|Area|USA|
|Attribute Characteristics| Categorical,Integer| 
|Number of Attributes|5|
|Missing Values?|Yes| 
|Year range|2009-2016|
# Source:
Downloaded from: https://www.census.gov/en.html
# Overview of data:
County Business Patterns (CBP) is an annual series that provides subnational economic data by industry. This series includes the number of establishments, employment during the week of March 12, first quarter payroll, and annual payroll. This data is useful for studying the economic activity of small areas; analyzing economic changes over time; and as a benchmark for other statistical series, surveys, and databases between economic censuses
# Data Set Information:
|Columns|	Description|
|----------|----------------|
|Year      | Year data information|
|State     | State Name|
|Countyfips      | Federal Information Processing Standards code which uniquely identified counties and county equivalents in the United States|
|est      | number of establishments, employment during the week of March 12|
|naics | North  American Industry  Classification  System  (NAICS)industries. A full list of  NAICS industry code can be found here (https://www.naics.com/business-lists/counts-by-naics-code/?) But we are considering only 3 code which is related to Health domain.|
# Attribute Information:
|Variable|	Type|
|----------|----------------|
|Year      | INT|
|State     | Object|
|countyfips     | Object|
|NAICS      | Object|
|est | INT|

## Distribution of Variables
 |     |est|
|----------|----------------|
|count|        27962|
|mean |        5.07|
|std |          11.70|
|min |          1.00|
|25% |       1.00|
|50% |        2.00 |
|75% |        4.00 |
|max |         313 |

| | State| Countyfips|
| :---         |     :---:     | :---: |
|count  |  27773 |   27962|
|unique |   51  |      2375|
|top   |  TX|  01055|
|freq  |    1257     |  24|

## Dataset preview

|year|countyfips|State|est|naics|
| :---         |     :---:      | ---: | :---:      | :---: |
|2009|1003 |AL|3|623220|
|2010|1003|AL|3|623220|
|2012|1003|AL|1|623220|
|2013|1003|AL|1|623220|
|2014|1003|AL|1|623220|
|2015|1003|AL|5|623220|
|2016|1003|AL|5|623220|


# Relevant Papers:
1.[Is Specialization Good for Regional Economic Development? Thomas Kemeny & Michael Storper](https://www.tandfonline.com/doi/full/10.1080/00343404.2014.899691)                                                                                  
2. [ Cummings et al. - 2014 - Race-ethnicity and geographic access to Medicaid substance use disorder treatment facilities in the United State](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4039494/)