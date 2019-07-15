
# Summary
# Dataset: County Business Patterns
|Variable| Value	|
|----------|----------------|
|Data Set Characteristics | Multivariate| 
|Number of Instances|27,963| 
|Area|USA|
|Attribute Characteristics| Categorical,Integer| 
|Number of Attributes|5|
|Missing Values?|Yes| 
|Year range|2009-2016|
|NAICS values considered|623220,622210,621420|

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
|naics | North  American Industry  Classification  System  (NAICS)industries. A full list of  NAICS industry code can be found here (https://www.census.gov/econ/isp/index.php) But we are considering only 3 code which is related to Health domain.622110 - General medical and surgical hospitals,621420 - Outpatient mental health and substance abuse centers and 623220 - Residential mental health and substance abuse facilities|

## Distribution of Variables
 |     |est|
|----------|----------------|
|count|        27962|
|mean |        5.07|
|std |          11.70|
|min |          1.00|
|50% |        2.00 |
|max |         313 |


|Variable|Values|
| :---         |     :---:      |
|Year|2009,2010,20112012,2013,2014,2015,2016 |
|countyfips|1001, 1003, 1005, ..., 56041, 56043, 56045|
|State|,AL,AK,AZ,AR,CA,CO,CT,DE,DC,FL,GA,GA,HI,ID,IL,IN,IA,KS,KY,LA,ME,MD,MA,MI,MN,MS,MO,MT,NE,NV,NH,NJ,NM,NY,NC,ND,OH,OK,OR,PA,RI,SC,SD,TN,TX,UT,VT,VA,WA,WV,WI|
|naics|623220,622210,621420|

# Relevant Papers:
1.[Is Specialization Good for Regional Economic Development? Thomas Kemeny & Michael Storper](https://www.tandfonline.com/doi/full/10.1080/00343404.2014.899691)                                                                                  
2. [ Cummings et al. - 2014 - Race-ethnicity and geographic access to Medicaid substance use disorder treatment facilities in the United State](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4039494/)