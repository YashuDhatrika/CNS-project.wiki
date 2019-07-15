
# Summary
# Dataset: Quarterly Census of Employment and Wages
|Variable| Value	|
|----------|----------------|
|Data Set Characteristics | Multivariate| 
|Number of Instances|134912| 
|Area|USA|
|Attribute Characteristics| Categorical,Integer,Float| 
|Number of Attributes|47|
|Missing Values?|Yes| 
|Year range|2010-2018|
|NAICS code considered|623220,622210,621420|
# Source:
Downloaded from: https://data.bls.gov/cew/doc/titles/industry/industry_titles.htm
# Overview of data:
The Quarterly Census of Employment and Wages (QCEW) program publishes a quarterly count of employment and wages reported by employers covering more than 95 percent of U.S. jobs, available at the county, MSA, state and national levels by industry.
# Data Set Information:
|Columns|	Description|
|----------|----------------|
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
|lq_month1_emplvl|Location quotientÊof the employment level for the first month of a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_month2_emplvl|Location quotientÊof the employment level for the second month of a given quarter relative to the U.S. (Rounded to the hundredths place)|
|lq_month3_emplvl|Location quotientÊof the employment level for the third month of a given quarter relative to the U.S. (Rounded to the hundredths place)|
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




## Data Dictionary
|Variable|	Values|
|----------|----------------|
|area_fips|1000,1001,1003,1005,1015,1017,1021,1033,1043,1045,1047,1049,1051,1055,1057,1061,1067,1069,1073,1075,1077,1079,1081,1083,1085,1089...........54305|
|own_code|1,2,3,5|
|industry_code|621420,622210,623220|
|agglvl_code|18,48,58,78|
|size_code|0|
|year|2011,2012...2018|
|qtr|1,2,3,4|
|disclosure_code|1-character disclosure code (either ' '(blank) or 'N' not disclosed)|


# Relevant Papers:
1.Currie, J., Jin, J. and Schnell, M., 2019. US Employment and Opioids: Is There a Connection?☆. In Health and Labor Markets (pp. 253-280). Emerald Publishing Limited.                
2. Betz, M.R. and Jones, L.E., 2018. Wage and employment growth in America’s drug epidemic: Is all growth created equal?. American journal of agricultural economics, 100(5), pp.1357-1374.
3.Gutierrez, I.A. and Michaud, P.C., 2019. Job Insecurity and Older Workers’ Mental Health in the United States☆', Health and Labor Markets (Research in Labor Economics, Volume 47).
