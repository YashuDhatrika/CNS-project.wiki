
# Summary
# Dataset: County Business Patterns
|Variable| Value	|
|----------|----------------|
|Data Set Characteristics | Multivariate| 
|Number of Instances|27,962| 
|Area|USA|
|Attribute Characteristics| Categorical,Integer| 
|Number of Attributes|5|
|Missing Values?|Yes (~1%)| 
|Year range|2009-2016|
|NAICS values considered|623220,622210,621420|

# Source:
Downloaded from: https://download.bls.gov/pub/time.series/la/
# Overview of data:
The Local Area Unemployment Statistics (LAUS) program is a federal-state cooperative effort in which monthly estimates of total employment and unemployment are prepared for approximately 7,000 areas:

* Census regions and divisions States
* Metropolitan Statistical Areas and Metropolitan NECTAS (New England City and Town Areas)
* Metropolitan Divisions and NECTA Divisions
* Micropolitan Statistical Areas and Micropolitan NECTAs
* Combined Metropolitan Statistical Areas and Combined NECTAs
* Small Labor Market Areas
* Counties and county equivalents
* Cities of 25,000 population or more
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


|Variable|  Values|
| ---         |---------|
|Year|2009,2010,20112012,2013,2014,2015,2016 |
|countyfips|1001, 1003, 1005, ..., 56041, 56043, 56045|
|State|AL,AK,AZ,AR,CA,CO,CT,DE,DC,FL,GA,GA,HI,ID,IL,IN,IA,KS,KY,LA,ME,MD,MA,MI,MN,MS,MO,MT,NE,NV,NH,NJ,NM,NY,NC,ND,OH,OK,OR,PA,RI,SC,SD,TN,TX,UT,VT,VA,WA,WV,WI|
|naics|623220,622210,621420|

# Relevant Papers:
1. Thomas Kemeny and Michael Storper. Is specialization good for regional economic development? Regional Studies, 49(6):1003–1018, 2015.                                                                               
2. Janet R Cummings, Hefei Wen, Michelle Ko, and Benjamin G Druss.Race/ethnicity and geographic access to Medicaid substance use disorder treatment facilities in the united states.JAMA Psychiatry, 71(2):190–196,2014.
3. Oliva, E.M., Trafton, J.A., Harris, A.H. and Gordon, A.J., 2013. Trends in opioid agonist therapy in the Veterans Health Administration: is supply keeping up with demand?. The American journal of drug and alcohol abuse, 39(2), pp.103-107.                                                                                                              
4. McCabe, S.E., Cranford, J.A. and West, B.T., 2008. Trends in prescription drug abuse and dependence, co-occurrence with other substance use disorders, and treatment utilization: results from two national surveys. Addictive Behaviors, 33(10), pp.1297-1305.
