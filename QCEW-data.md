
# Summary
# Dataset: Quarterly Census of Employment and Wages, NAICS –623220,622210,621420
|Variable| Value	|
|----------|----------------|
|Data Set Characteristics | Multivariate| 
|Number of Instances|~1.3 M| 
|Area|USA|
|Attribute Characteristics| Categorical,Integer,Float| 
|Number of Attributes|47|
|Missing Values?|Yes| 
|Year range|2010-2018|
# Source:
Downloaded from: https://data.bls.gov/cew/doc/titles/industry/industry_titles.htm
# Overview of data:
The Quarterly Census of Employment and Wages (QCEW) program publishes a quarterly count of employment and wages reported by employers covering more than 95 percent of U.S. jobs, available at the county, MSA, state and national levels by industry.
# Data Set Information:
|Columns|	Description|
|----------|----------------|
|naics | North  American Industry  Classification  System  (NAICS)industries. A full list of  NAICS industry code can be found here (https://www.naics.com/business-lists/counts-by-naics-code/?) But we are considering only 3 code which is related to Health domain.|
|area_fips|5-character FIPS code|
|own_code|1-character ownership code|
|industry_code|6-characterÊindustry code (NAICS, SuperSector)|
|agglvl_code|2-characterÊaggregation level code|
|size_code|1-characterÊsize code|
|year|4-character year|
|qtr|1-character quarter (always A for annual)|
|disclosure_code|1-character disclosure code (either ' '(blank) or 'N' not disclosed)|
|qtrly_estabs|Count of establishments for a given quarter|
|month1_emplvl|Employment level for the first month of a given quarter|
|month2_emplvl|Employment level for the second month of a given quarter|
|month3_emplvl|Employment level for the third month of a given quarter|
|total_qtrly_wages|Total wages for a given quarter|
|taxable_qtrly_wages|Taxable wages for a given quarter|
|qtrly_contributions|Quarterly contributions for a given quarter|
|avg_wkly_wage|Average weekly wage for a given quarter|
|lq_disclosure_code|1-character location-quotient disclosure code (either ' '(blank) or 'N' not disclosed|
|lq_qtrly_estabs|Location quotientÊof the quarterly establishment count relative to the U.S. (Rounded to the hundredths place)|
|lq_month1_emplvl|Location quotientÊof the emloyment level for the first month of a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_month2_emplvl|Location quotientÊof the emloyment level for the second month of a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_month3_emplvl|Location quotientÊof the emloyment level for the third month of a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_total_qtrly_wages|Location quotientÊof the total wages for a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_taxable_qtrly_wages|Location quotientÊof the total taxable wages for a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_qtrly_contributions|Location quotientÊof the total contributions for a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_avg_wkly_wage|Location quotientÊof the average weekly wage for a given quarter relative to the U.S. (Rounded to the hundredths place)|
|oty_disclosure_code|1-character over-the-year disclosure code (either ' '(blank) or 'N' not disclosed)|
|oty_qtrly_estabs_chg|Over-the-year changeÊin the count of establishments for a given quarter|
|oty_qtrly_estabs_pct_chg|Over-the-year percent changeÊin the count of establishments for a given quarter (Rounded to the tenths place)|
|oty_month1_emplvl_chg|Over-the-year changeÊin the first month's employment level of a given quarter|
|oty_month1_emplvl_pct_chg|Over-the-year percent changeÊin the first month's employment level of a given quarter (Rounded to the tenths place)|
|oty_month2_emplvl_chg|Over-the-year changeÊin the second month's employment level of a given quarter|
|oty_month2_emplvl_pct_chg|Over-the-year percent changeÊin the second month's employment level of a given quarter (Rounded to the tenths place)|
|oty_month3_emplvl_chg|Over-the-year changeÊin the third month's employment level of a given quarter|
|oty_month3_emplvl_pct_chg|Over-the-year percent changeÊin the third month's employment level of a given quarter (Rounded to the tenths place)|
|oty_total_qtrly_wages_chg|Over-the-year changeÊin total quarterly wages for a given quarter|
|oty_total_qtrly_wages_pct_chg|Over-the-year percent changeÊin total quarterly wages for a given quarter (Rounded to the tenths place)|
|oty_taxable_qtrly_wages_chg|Over-the-year changeÊin taxable quarterly wages for a given quarter|
|oty_taxable_qtrly_wages_pct_chg|Over-the-year percent changeÊin taxable quarterly wages for a given quarter (Rounded to the tenths place)|
|oty_qtrly_contributions_chg|Over-the-year changeÊin quarterly contributions for a given quarter|
|oty_qtrly_contributions_pct_chg|Over-the-year percent changeÊin quarterly contributions for a given quarter (Rounded to the tenths place)|
|oty_avg_wkly_wage_chg|Over-the-year changeÊin average weekly wage for a given quarter|
|oty_avg_wkly_wage_pct_chg|Over-the-year percent changeÊin average weekly wage for a given quarter (Rounded to the tenths place)|

# Attribute Information:
|Variable|	Type|
|----------|----------------|
|area_fips|object|
|own_code|object|
|industry_code|object|
|agglvl_code|object|
|size_code|object|
|year|int64|
|qtr|int64|
|disclosure_code|object|
|area_title|object|
|own_title|object|
|industry_title|object|
|agglvl_title|object|
|size_title|object|
|qtrly_estabs_count|int64|
|month1_emplvl|int64|
|month2_emplvl|int64|
|month3_emplvl|int64|
|total_qtrly_wages|int64|
|taxable_qtrly_wages|int64|
|qtrly_contributions|int64|
|avg_wkly_wage|int64|
|lq_disclosure_code|object|
|lq_qtrly_estabs_count|float64|
|lq_month1_emplvl|float64|
|lq_month2_emplvl|float64|
|lq_month3_emplvl|float64|
|lq_total_qtrly_wages|float64|
|lq_taxable_qtrly_wages|float64|
|lq_qtrly_contributions|float64|
|lq_avg_wkly_wage|float64|
|oty_disclosure_code|object|
|oty_qtrly_estabs_count_chg|int64|
|oty_qtrly_estabs_count_pct_chg|float64|
|oty_month1_emplvl_chg|int64|
|oty_month1_emplvl_pct|float64|
|oty_month2_emplvl_chg|int64|
|oty_month2_emplvl_pct|float64|
|oty_month3_emplvl_chg|int64|
|oty_month3_emplvl_pct|float64|
|oty_total_qtrly_wages_chg|int64|
|oty_total_qtrly_wages_pct|float64|
|oty_taxable_qtrly_wages_chg|int64|
|oty_taxable_qtrly_wages_chg.1|float64|
|oty_qtrly_contributions_chg|int64|
|oty_qtrly_contributions_pct|float64|
|oty_avg_wkly_wage_chg|int64|
|oty_avg_wkly_wage_pct|float64|


## Distribution of Variables
||qtr|qtrly_estabs_count|month1_emplvl|month2_emplvl|
|----------|--------|-----|----|-----|
|count|134912|134912|134912|134912|
|mean|2.5|12.975658|332.919325|333.626957|
|std|1.118038|162.494492|4702.456743|4712.149692|
|min|1|0|0|0|
|max|4|10793|243842|244869|

||month3_emplvl|oty_month3_emplvl_chg|oty_month3_emplvl_pct|oty_total_qtrly_wages_chg|
|----------|--------|-----|----|-----|
|count|134912|134912|134912|134912|
|mean|334.300537|8.059468|0.795551|153300.1|
|std|4721.605766|167.775338|10.608329|3009135|
|min|0|-5829|-100|-102291000|
|max|244976|11688|954.5|244829900|

||oty_total_qtrly_wages_pct|oty_taxable_qtrly_wages_chg|oty_taxable_qtrly_wages_chg.1|oty_qtrly_contributions_chg|
|----------|--------|-----|----|-----|
|count|134912|134912|134912|134912|
|mean|1.282465|30274.17|2.251442|476.2977|
|std|12.348581|747309|38.614263|30741.13|
|min|-100|-36180790|-100|-1541473|
|max|1511.6|85603100|5131.6|3825162|

||oty_avg_wkly_wage_chg|oty_avg_wkly_wage_pct|oty_qtrly_contributions_pct|
|----------|--------|-----|----|
|count|134912|134912|134912|
|mean|2.643523|0.496079|4.131311|
|std|49.283226|5.665173|158.514274|
|min|-7401|-100|-100|
|max|7575|732.6|34300|




## Dataset preview

|area_fips|own_code|industry_code|agglvl_code|size_code|year|qtr|disclosure_code|area_title|own_title|industry_title|agglvl_title|size_title|qtrly_estabs_count|month1_emplvl|month2_emplvl|month3_emplvl|total_qtrly_wages|taxable_qtrly_wages|qtrly_contributions|avg_wkly_wage|lq_disclosure_code|lq_qtrly_estabs_count|lq_month1_emplvl|lq_month2_emplvl|lq_month3_emplvl|lq_total_qtrly_wages|lq_taxable_qtrly_wageslq_qtrly_contributions|lq_avg_wkly_wage|oty_disclosure_code|oty_qtrly_estabs_count_chg|oty_qtrly_estabs_count_pct_chg|oty_month1_emplvl_chg|oty_month1_emplvl_pct|oty_month2_emplvl_chg|oty_month2_emplvl_pct|oty_month3_emplvl_chg|oty_month3_emplvl_pct|oty_total_qtrly_wages_chg|oty_total_qtrly_wages_pct|oty_taxable_qtrly_wages_chg|oty_taxable_qtrly_wages_chg|oty_qtrly_contributions_chg|oty_qtrly_contributions_pct|oty_avg_wkly_wage_chg|oty_avg_wkly_wage_pct|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|------|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1000|5|621420|58|0|2010|1||Alabama -- Statewide|Private|Outpatient mental health centers|State, NAICS 6-digit -- by ownership sector|All establishment sizes|73|1443|1428|1453|11489012|7954663|212555|613||0.77|0.58|0.58|0.59|0.67|1.070.94|1.14||9|14.1|154|11.9|142|11|161|12.5|863387|8.1|840668|11.8|119892|129.4|-21|-3.3|
|1000|5|621420|58|0|2010|2||Alabama -- Statewide|Private|Outpatient mental health centers|State, NAICS 6-digit -- by ownership sector|All establishment sizes|74|1472|1487|1504|11915761|2449752|66877|616||0.78|0.59|0.6|0.61|0.62|0.990.89|1.04||11|17.5|178|13.8|198|15.4|205|15.8|1052683|9.7|348437|16.6|40880|157.2|-30|-4.6|
|1015|5|621420|78|0|2010|1||Calhoun County, Alabama|Private|Outpatient mental health centers|County, NAICS 6-digit -- by ownership sector|All establishment sizes|3|27|27|27|220572|96410|2775|628||1.47|0.42|0.42|0.42|0.54|0.590.55|1.27|N|1|50|0|0|0|0|0|0|0|0|0|0|0|0|0|0|
|1047|3|621420|78|0|2010|1||Dallas County, Alabama|Local Government|Outpatient mental health centers|County, NAICS 6-digit -- by ownership sector|All establishment sizes|5|129|127|131|790395|0|0|471||218.75|98.28|97.1|99.9|94.14|00|0.96||0|0|1|0.8|1|0.8|0|0|-31128|-3.8|0|0|0|0|-21|-4.3|
|1047|3|621420|78|0|2010|2||Dallas County, Alabama|Local Government|Outpatient mental health centers|County, NAICS 6-digit -- by ownership sector|All establishment sizes|5|129|135|131|797636|0|0|466||216.58|98.22|101.93|100.19|90.15|00|0.9||0|0|-6|-4.4|2|1.5|0|0|7183|0.9|0|0|0|0|9|2|
|1047|3|621420|78|0|2010|3||Dallas County, Alabama|Local Government|Outpatient mental health centers|County, NAICS 6-digit -- by ownership sector|All establishment sizes|5|128|131|127|782426|0|0|468||220.35|99.27|101.45|98.26|82.48|00|0.83||0|0|-4|-3|-3|-2.2|-9|-6.6|-6917|-0.9|0|0|0|0|15|3.3|
|1047|3|621420|78|0|2010|4||Dallas County, Alabama|Local Government|Outpatient mental health centers|County, NAICS 6-digit -- by ownership sector|All establishment sizes|5|132|132|135|813732|0|0|471||221.95|103.35|103.52|105.62|88.1|00|0.85||0|0|-2|-1.5|2|1.5|7|5.5|16307|2|0|0|0|0|2|0.4|



# Relevant Papers:
1.[Is Specialization Good for Regional Economic Development? Thomas Kemeny & Michael Storper](https://www.tandfonline.com/doi/full/10.1080/00343404.2014.899691)
