### Data Preparation of 2014 CRCT & EOCT Data

#### Student level data preparation

In the source code below, the data supplied by the Hawaii Department of Education is a pipe delimited file named Hawaii_Data_LONG_2014.txt and is located in the relative folder 
Data/Base_Files. Following the text data being read into R, the data is cleaned up variable by variable to ensure that it matches previously established data naming conventions. 

```R
```

Note that the naming conventions associated with Georgia CRCT and EOCT data provided by the DOE and the naming conventions used by the SGP Package are different. The
[SGP Package](http://www.sgp.io) accommodates different state data naming conventions through the use of a meta-data lookup table
embedded within the [SGPstateData](https://github.com/CenterForAssessment/SGPstateData) Rdata object in the package. The variable name lookup table for 
Hawaii is shown below with **names.provided** giving the state specific names, **names.sgp** the SGP Package specific names, **names.type** giving the type 
associated with the variable which is used within [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) to construct 
group summaries, **names.info** providing meta-data associated with the variable, and **names.output** a Boolean indicator of whether variable should be used
with [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R).

|names.provided|names.sgp|names.type|names.info|names.output|
|--------------|---------|----------|----------|------------|
|Year|YEAR|time|Year (testing year) associated with record||
|IDNO|ID|individual|Unique student identifier||
|LName|LAST_NAME|label|Last name of student||
|FName|FIRST_NAME|label|First name of student||
|Gr|GRADE|institution_level|Grade level of test taken||
|Domain|CONTENT_AREA|content|Content area (Mathematics or Reading)||
|Scale_Score|SCALE_SCORE|measure|Student scale score||
|Proficiency_Level|ACHIEVEMENT_LEVEL|measure|Achievement level associated with student score||
|SCode_Admin_Rollup|SCHOOL_NUMBER|institution|School number rolled up for administration purposes possibly containing multiple SCHOOL_NUMBERs||
|School_Admin_Rollup|SCHOOL_NAME|label|School name rolled up for administration purposes possibly containing multiple SCHOOL_NUMBERs||
|GradeRange|GRADE_RANGE|institution_type|Grade range of school||
|SchlType|SCHOOL_TYPE|institution_type|Type of School (Charter/DOE/Special)||
|EMH.Level|EMH_LEVEL|institution_type|Elementary/Middle/High School designation||
|Type|SCHOOL_LEVEL|institution_type|Elementary/Elementary-Middle/Middle/Middle-High/High School designation||
|DCode|DISTRICT_NUMBER|institution|District number||
|District|DISTRICT_NAME|label|District name||
|CCode|COMPLEX_NUMBER|institution|Complex number||
|Complex|COMPLEX_NAME|label|Complex name||
|CACode|COMPLEX_AREA_NUMBER|institution|Complex area number||
|Complex.Area|COMPLEX_AREA_NAME|label|Complex area name||
|ETHNICITY|ETHNICITY|demographic|Student ethnicity combining FED7 and DOE for Native Hawaiian|TRUE|
|DOE_Ethnic|ETHNICITY_DOE|demographic|Student ethnicity using DOE categories|TRUE|
|Fed5_Ethnic|ETHNICITY_FED5|demographic|Student ethnicity using FED 5 categories|FALSE|
|Fed7_Ethnic|ETHNICITY_FED7|demographic|Student ethnicity using FED 7 categories|FALSE|
|Disadv|DISADVANTAGED_STATUS|demographic|Disadvantaged status|TRUE|
|ELL|ELL_STATUS|demographic|Student ELL status indicator|TRUE|
|ELL_STATUS_MULTILEVEL|ELL_STATUS_MULTILEVEL|demographic|Student ELL multi-level status indicator|TRUE|
|SpEd|SPECIAL_EDUCATION_STATUS|demographic|Student special education status indicator|TRUE|
|Sex|GENDER|demographic|Student gender|TRUE|
|Source|TEST_ADMINISTRATION|type of test|HSA/HSAA/HLIP/HAPA/Linapuni||
|Migrant|MIGRANT_STATUS|demographic|Student migrant status|TRUE|
|HIGH_NEED_STATUS|HIGH_NEED_STATUS|demographic|High need status flag|TRUE|
|HIGH_NEED_STATUS_DEMOGRAPHIC|HIGH_NEED_STATUS_DEMOGRAPHIC|demographic|High need status flag indicating ELL or SPED or DISADVANTAGED|TRUE|
|FSY|FULL_SCHOOL_YEAR_STATUS|demographic|Full school year status indicator|TRUE|
|SCHOOL_ENROLLMENT_STATUS|SCHOOL_ENROLLMENT_STATUS|institution_inclusion|School inclusion/accountability indicator||
|DISTRICT_ENROLLMENT_STATUS|DISTRICT_ENROLLMENT_STATUS|institution_inclusion|District inclusion/accountability indicator||
|COMPLEX_ENROLLMENT_STATUS|COMPLEX_ENROLLMENT_STATUS|institution_inclusion|Complex inclusion/accountability indicator||
|COMPLEX_AREA_ENROLLMENT_STATUS|COMPLEX_AREA_ENROLLMENT_STATUS|institution_inclusion|Complex Area inclusion/accountability indicator||
|STATE_ENROLLMENT_STATUS|STATE_ENROLLMENT_STATUS|institution_inclusion|State inclusion/accountability indicator||
|VALID_CASE|VALID_CASE|individual inclusion|Valid case indicator||

