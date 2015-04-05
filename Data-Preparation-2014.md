## Data Preparation of 2014 CRCT & EOCT Data

### Student level data preparation

In the source code below, data is supplied by the Georgia DOE Information Technology and subsequently clean and processed using a two step process:

  1a. In the first step the data is clean using the .sql script below wherein variables are invalidated based upon business rules specified in the sql code itself. The
result is an exportable pipe delimited file where VALID_CASES are unique by CONTENT_AREA, YEAR, ID, and YEAR_WITHIN.

  1b. In the second step the clean data from step 1 is read into [R](http://www.r-project.org/) and modified slightly with regard to variable types/classes. The result is
an Rdata file that is suitable for analysis with the [SGP Package](http://www.sgp.io).


#### Step 1a: Cleaning data with SQL

```sql
/**Delete the retest data from the unmatched files**/
DELETE FROM [2014 CRCT and EOCT Final Matched Data]..[eoct2014_unmatched_sys777-89x_pipe]
WHERE retest_indicator='Y'

/**Recode and Merge all 4 files  4763841 **/

DROP TABLE [2014 CRCT and EOCT Data]..[2014_AllMatchedData]
select SCHOOL_YEAR, SR_SYSTEM_ID, SR_SCHOOL_ID, GTID, LAST_NAME,  MIDDLE_NAME, FIRST_NAME,BIRTH_DATE, AYP_GRADE AS GRADE, AYP_GRADE AS GRADE_REPORTED, ASSESSMENT_TYPE_CODE, ADMINISTRATION_PERIOD, 
case
when SUBJECT_CODE='REA' then 'READING'
when SUBJECT_CODE='ELA' then 'ELA'
when SUBJECT_CODE='MAT' then 'MATHEMATICS'
when SUBJECT_CODE='SCI' then 'SCIENCE'
when SUBJECT_CODE='SOC' then 'SOCIAL_STUDIES'
else 'NULL'
end 
as SUBJECT_CODE, AYP_SCALE_SCORE as SCALE_SCORE,
case
when AYP_PERF_LEVEL='1' then 'Does Not Meet Expectations'
when AYP_PERF_LEVEL='2' then 'Meets Expectations'
when AYP_PERF_LEVEL='3' then 'Exceeds Expectations'
Else AYP_PERF_LEVEL
end
as Performance_level,
case
when RACE_CODE='H' then 'Hispanic' 
when RACE_CODE='B' then 'African-American/Black'
when RACE_CODE='I' then 'American Indian/Alaskan Native'
when RACE_CODE='P' then 'Pacific Islander'
when RACE_CODE='A' then 'Asian'
when RACE_CODE='S' then 'Asian'
when RACE_CODE='W' then 'White'
when RACE_CODE='M' then 'Two or More Races'
Else ''
end 
as RACE_CODE,
case
when gender_code='F' then 'Female'
when gender_code='M' then 'Male'
Else gender_code
end
as GENDER_CODE,
case
when ED='Y' then 'Economically Disadvantaged: Yes'
when ED='N' then 'Economically Disadvantaged: No'
Else ED
end
as ED,
case
when SWD='Y' then 'Student with Disability: Yes'
when SWD='N' then 'Student with Disability: No'
Else SWD
end
as SWD,
case
when LEP='Y' then 'LEP: Yes'
when LEP='N' then 'LEP: No'
else LEP
end
as LEP,
case
when GIFT='Y' then 'Gifted: Yes'
when GIFT='N' then 'Gifted: No'
else GIFT
end
as GIFT, 
case
when TAR in ('2','3') then 'TAR'
when PTNA='1' then 'PTNA'
when DNA='1' then 'DNA'
else ''
end
as ADMIN_INVALIDATION, '' AS TEST_OUT_ADMINISTRATION, MATCH_STATUS,
case
when ADMINISTRATION_PERIOD='Winter' then 1
when ADMINISTRATION_PERIOD='Spring' then 2
when ADMINISTRATION_PERIOD='Summer' then 3
else 'NULL'
end
as YEAR_WITHIN,
'Enrolled School: Yes' as SCHOOL_ENROLLMENT_STATUS,
'Enrolled District: Yes' as DISTRICT_ENROLLMENT_STATUS,
'Enrolled State: Yes' AS STATE_ENROLLMENT_STATUS
into [2014 CRCT and EOCT Data]..[2014_AllMatchedData]
FROM (SELECT *,'M' as MATCH_STATUS FROM [2014 CRCT and EOCT Final Matched Data]..[fy2014_crct-matched_20140904_pipe]
UNION ALL
select SCHOOL_YEAR, TEST_SYSTEM_ID AS SR_SYSTEM_ID, TEST_SCHOOL_ID AS SR_SCHOOL_ID, TEST_STUDENT_ID AS SR_STUDENT_ID,GTID,STUDENT_FIRST_NAME AS FIRST_NAME, STUDENT_MI AS MIDDLE_NAME, STUDENT_LAST_NAME AS LAST_NAME,
BIRTH_DATE, GRADE AS STUDENT_GRADE_LEVEL ,AYP_GRADE, ASSESSMENT_TYPE_CODE, ADMINISTRATION_PERIOD, SUBJECT_CODE, RACE_CODE, GENDER AS GENDER_CODE,'' AS ED,'' AS SWD, '' AS LEP, '' AS GIFT, AYP_SCALE_SCORE, AYP_PERF_LEVEL, TAR,AYP_CTBRC, PTNA,DNA, 'U' MATCH_STATUS
from [2014 CRCT and EOCT Final Matched Data]..[crct2014_unmatched_sys89x_pipe]
)  G
UNION ALL
select SCHOOL_YEAR, SR_SYSTEM_ID, SR_SCHOOL_ID, GTID, LAST_NAME,  MIDDLE_NAME, FIRST_NAME,BIRTH_DATE ,'EOCT' AS GRADE ,STUDENT_GRADE_LEVEL as GRADE_REPORTED, 'EOCT' as ASSESSMENT_TYPE_CODE, ADMINISTRATION_PERIOD,
case
when ASSESSMENT_SUBJECT_CODE='02GEO' then 'GEOMETRY'
when ASSESSMENT_SUBJECT_CODE='039TH' then 'GRADE_9_LIT'
when ASSESSMENT_SUBJECT_CODE='04AME' then 'AMERICAN_LIT'
when ASSESSMENT_SUBJECT_CODE='05BIO' then 'BIOLOGY'
when ASSESSMENT_SUBJECT_CODE='06PHY' then 'PHYSICAL_SCIENCE'
when ASSESSMENT_SUBJECT_CODE='07USH' then 'US_HISTORY'
when ASSESSMENT_SUBJECT_CODE='08ECO' then 'ECONOMICS'
when ASSESSMENT_SUBJECT_CODE='09MA1' then 'MATHEMATICS_I'
when ASSESSMENT_SUBJECT_CODE='10MA2' then 'MATHEMATICS_II'
when ASSESSMENT_SUBJECT_CODE='11CAL' then 'COORDINATE_ALGEBRA'
when ASSESSMENT_SUBJECT_CODE='12AGE' then 'ANALYTIC_GEOMETRY'
else 'NULL'
end 
as Subject_code, SCALE_SCORE,
case
when Performance_level='1' then 'Does Not Meet Expectations'
when Performance_level='2' then 'Meets Expectations'
when Performance_level='3' then 'Exceeds Expectations'
Else Performance_level
end
as Performance_level,
case
when RACE_CODE='H' then 'Hispanic' 
when RACE_CODE='B' then 'African-American/Black'
when RACE_CODE='I' then 'American Indian/Alaskan Native'
when RACE_CODE='P' then 'Pacific Islander'
when RACE_CODE='A' then 'Asian'
when RACE_CODE='S' then 'Asian'
when RACE_CODE='W' then 'White'
when RACE_CODE='M' then 'Two or More Races'
Else ''
end 
as RACE_CODE,
case
when gender_code='F' then 'Female'
when gender_code='M' then 'Male'
Else gender_code
end
as GENDER_CODE,
case
when ED='Y' then 'Economically Disadvantaged: Yes'
when ED='N' then 'Economically Disadvantaged: No'
Else ED
end
as ED,
case
when SWD='Y' then 'Student with Disability: Yes'
when SWD='N' then 'Student with Disability: No'
Else SWD
end
as SWD,
case
when LEP='Y' then 'LEP: Yes'
when LEP='N' then 'LEP: No'
else LEP
end
as LEP,
case
when GIFT='Y' then 'Gifted: Yes'
when GIFT='N' then 'Gifted: No'
else GIFT
end
as GIFT, 
case
when PTNA_INDICATOR='Y' then 'PTNA'
when DNA_INDICATOR='Y' then 'DNA'
else ''
end
as ADMIN_INVALIDATION, TEST_OUT_ADMINISTRATION, MATCH_STATUS,
case
when ADMINISTRATION_PERIOD='Winter' then 1
when ADMINISTRATION_PERIOD='Spring' then 2
when ADMINISTRATION_PERIOD='Summer' then 3
else 'NULL'
end
as YEAR_WITHIN,
'Enrolled School: Yes' as SCHOOL_ENROLLMENT_STATUS,
'Enrolled District: Yes' as DISTRICT_ENROLLMENT_STATUS,
'Enrolled State: Yes' AS STATE_ENROLLMENT_STATUS
from (
SELECT *, 'M' AS MATCH_STATUS FROM [2014 CRCT and EOCT Final Matched Data]..[fy2014_eoct-matched_20140904_pipe]
UNION ALL
SELECT SCHOOL_YEAR, TEST_SYSTEM_ID AS SR_SYSTEM_ID, TEST_SCHOOL_ID AS SR_SCHOOL_ID, STUDENT_FIRST_NAME AS FIRST_NAME, STUDENT_MI AS MIDDLE_NAME,STUDENT_LAST_NAME AS LAST_NAME, TEST_STUDENT_ID AS STUDENT_ID, TEST_RECORD_GRADE_FIELD AS STUDENT_GRADE_LEVEL,TEST_RECORD_GRADE_FIELD, GTID,  BIRTH_DATE,SUBJ_CODE AS ASSESSMENT_SUBJECT_CODE ,  SCALE_SCORE, PERFORMANCE_LEVEL, RACE_CODE, GENDER_CODE, '' AS ED, '' AS SWD, '' AS LEP, '' AS GIFT,
PTNA_INDICATOR, DNA_INDICATOR,  IRREGULAR_ADMIN_INDICATOR, GRADE_CONVERSION, ADMINISTRATION_PERIOD, PIV_INDICATOR, '' AS TEST_OUT_ADMINISTRATION , 'U' AS MATCH_STATUS
FROM [2014 CRCT and EOCT Final Matched Data]..[eoct2014_unmatched_sys777-89x_pipe]
) I


/**Clean the data**/


/**step 1: invalidate test-out students and bad GTIDs**/

ALTER TABLE [2014 CRCT and EOCT Data]..[2014_AllMatchedData]
ADD VALID_CASE varchar(50)

/**4607 rows affected**/
update [2014 CRCT and EOCT Data]..[2014_AllMatchedData]
set VALID_CASE='INVALID_CASE'
where TEST_OUT_ADMINISTRATION='Y' or  SCALE_SCORE=''

select * from [2014 CRCT and EOCT Data]..[2014_AllMatchedData]
where TEST_OUT_ADMINISTRATION='Y' or SCALE_SCORE=''

/**108 rows affected**/
update [2014 CRCT and EOCT Data]..[2014_AllMatchedData]
set VALID_CASE='INVALID_CASE'
where GTID='' or GTID='..........'


/**step 2: Invalidate the duplicate scores that are in the same admin period: 4763841**/

drop table [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean1]
select *, ROW_NUMBER() over(partition by VALID_CASE,SCHOOL_YEAR, GRADE, SUBJECT_CODE, GTID, MATCH_STATUS, ADMINISTRATION_PERIOD order by Scale_Score Desc) as Rownumber_dup1
into [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean1]
from [2014 CRCT and EOCT Data]..[2014_AllMatchedData]


/**1781 row(s) affected**/
update [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean1]
set VALID_CASE='INVALID_CASE'
where  Rownumber_dup1<> 1 

/**4757431 row(s) affected**/
update [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean1]
set VALID_CASE='VALID_CASE'
where  VALID_CASE is null

/**step 3: Invalidate students who have two difference grades**/


drop table [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean2]
select *, ROW_NUMBER() over(partition by VALID_CASE,SCHOOL_YEAR, SUBJECT_CODE, GTID, administration_period order by grade Desc) as Rownumber_dup2
into [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean2]
from [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean1]


/**348 row(s) affected**/
update [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean2]
set VALID_CASE='INVALID_CASE'
where  Rownumber_dup2<> 1 


/** create first and last observation indicators for the same year repeater and block scheduler: 4763841**/

drop table [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean3]
select * 
into [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean3]
from (
select *,
case 
when Rownumber_AdminType_Asc=1 then '1' 
else ''
end 
as First_observation,
case
when Rownumber_AdminType_Desc=1 then '1'
else ''
end
as Last_observation
from (
select *, ROW_NUMBER() over(partition by valid_case,Subject_code,GTID order by YEAR_WITHIN Asc) as Rownumber_AdminType_Asc,ROW_NUMBER() over(partition by valid_case,Subject_code,GTID order by YEAR_WITHIN Desc) as Rownumber_AdminType_Desc
from [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean2]
) h
) g


/**Combine data with previous years 23504724**/

drop table [All Data 2009_2014]..[2010_2014AllData]
select VALID_CASE, SCHOOL_YEAR, SR_SYSTEM_ID, SCHOOL_NUMBER, GTID, GRADE, GRADE_REPORTED, SCALE_SCORE, MATCH_STATUS, SUBJECT_CODE, ADMIN_INVALIDATION, 
ADMINISTRATION_PERIOD, RACE_CODE, gender_code, ED, SWD, Performance_level AS ACHIVEMENT_LEVEL, LEP, YEAR_WITHIN, SCHOOL_ENROLLMENT_STATUS, DISTRICT_ENROLLMENT_STATUS, 
STATE_ENROLLMENT_STATUS, FIRST_OBSERVATION, LAST_OBSERVATION,'' as GIFT 
into [All Data 2009_2014]..[2010_2014AllData]
from [2009_2013LongData]..Georgia_Data_LONG
where valid_case='VALID_CASE' 
union all
select VALID_CASE, SCHOOL_YEAR, SR_SYSTEM_ID, SR_SCHOOL_ID as SCHOOL_NUMBER, GTID, GRADE, GRADE_REPORTED, SCALE_SCORE, MATCH_STATUS, SUBJECT_CODE, ADMIN_INVALIDATION, 
ADMINISTRATION_PERIOD, RACE_CODE, gender_code, ED, SWD, Performance_level AS ACHIVEMENT_LEVEL, LEP, YEAR_WITHIN, SCHOOL_ENROLLMENT_STATUS, DISTRICT_ENROLLMENT_STATUS, 
STATE_ENROLLMENT_STATUS, FIRST_OBSERVATION, LAST_OBSERVATION  , GIFT
from [2014 CRCT and EOCT Data]..[2014_AllMatchedData_clean3]
where SCHOOL_YEAR='2014'


/**Export "[All Data 2009_2014]..[2010_2014AllData]" to pipe delimited text file**/
```




#### Step 1b: Creating an R version of the cleaned data

After text data from the Information Technology department has been cleaned using the above SQL script, a pipe delimited text file is out and
needs to be read into [R](http://www.r-project.org/) in order to create an [R](http://www.r-project.org/) based data set to be used for 
SGP calculations. The [R](http://www.r-project.org/) script below reads pipe delimited data into `R` and variable by variable tidies up the
data for subsequent analysis in the SGP package.


```R
###################################################################################
###
### Script to read in data and create LONG data in R for 2014 Georgia CRCT/EOCT
###
###################################################################################

### Load packages

require(data.table)


### Load data

Georgia_Data_LONG_2014 <- fread("Data/Base_Files/Georgia_Data_LONG_2014_Step_1a.txt", colClasses=rep("character", 27))


### Tidy up date

Georgia_Data_LONG_2014[,SCHOOL_YEAR:=as.character(SCHOOL_YEAR)]

Georgia_Data_LONG_2014$SCHOOL_NUMBER <- Georgia_Data_LONG_2014$SR_SYSTEM_ID*10000 + Georgia_Data_LONG_2014$SCHOOL_NUMBER
Georgia_Data_LONG_2014[which(SR_SYSTEM_ID >1000), SCHOOL_NUMBER:=SR_SYSTEM_ID]
Georgia_Data_LONG_2014[, SCHOOL_NUMBER:=as.integer(SCHOOL_NUMBER)]

Georgia_Data_LONG_2014[, FIRST_NAME:=as.factor(FIRST_NAME)]
Georgia_Data_LONG_2014[, MIDDLE_NAME:=as.factor(MIDDLE_NAME)]
Georgia_Data_LONG_2014[, LAST_NAME:=as.factor(LAST_NAME)]

Georgia_Data_LONG_2014[GRADE=="03", GRADE:="3"]
Georgia_Data_LONG_2014[GRADE=="04", GRADE:="4"]
Georgia_Data_LONG_2014[GRADE=="05", GRADE:="5"]
Georgia_Data_LONG_2014[GRADE=="06", GRADE:="6"]
Georgia_Data_LONG_2014[GRADE=="07", GRADE:="7"]
Georgia_Data_LONG_2014[GRADE=="08", GRADE:="8"]

Georgia_Data_LONG_2014[, GRADE_REPORTED:=as.integer(GRADE_REPORTED)]

Georgia_Data_LONG_2014[,SCALE_SCORE:=as.numeric(SCALE_SCORE)]

Georgia_Data_LONG_2014[ADMIN_INVALIDATION=="",ADMIN_INVALIDATION:=as.character(NA)]

Georgia_Data_LONG_2014[, ADMINISTRATION_PERIOD:=toupper(ADMINISTRATION_PERIOD)]

Georgia_Data_LONG_2014[,RACE_CODE:=as.factor(RACE_CODE)]
levels(Georgia_Data_LONG_2014$RACE_CODE)[1] <- NA

Georgia_Data_LONG_2014[,GENDER_CODE:=as.factor(GENDER_CODE)]
levels(Georgia_Data_LONG_2014$GENDER_CODE)[1] <- NA

Georgia_Data_LONG_2014[,ED:=as.factor(ED)]
levels(Georgia_Data_LONG_2014$ED)[1] <- NA

Georgia_Data_LONG_2014[,SWD:=as.factor(SWD)]
levels(Georgia_Data_LONG_2014$SWD)[1] <- NA

Georgia_Data_LONG_2014[,LEP:=as.factor(LEP)]
levels(Georgia_Data_LONG_2014$LEP)[1] <- NA

Georgia_Data_LONG_2014[,PERFORMANCE_LEVEL:=factor(PERFORMANCE_LEVEL, levels=c("Does Not Meet Expectations", "Meets Expectations", "Exceeds Expectations"), ordered=TRUE)]

Georgia_Data_LONG_2014[,SCHOOL_ENROLLMENT_STATUS:=factor(SCHOOL_ENROLLMENT_STATUS, levels=c("Enrolled School: No", "Enrolled School: Yes"), labels=c("Enrolled School: No", "Enrolled School: Yes"))]

Georgia_Data_LONG_2014[,DISTRICT_ENROLLMENT_STATUS:=factor(DISTRICT_ENROLLMENT_STATUS, levels=c("Enrolled District: No", "Enrolled District: Yes"), labels=c("Enrolled District: No", "Enrolled District: Yes"))]

Georgia_Data_LONG_2014[,STATE_ENROLLMENT_STATUS:=factor(STATE_ENROLLMENT_STATUS, levels=c("Enrolled State: No", "Enrolled State: Yes"), labels=c("Enrolled State: No", "Enrolled State: Yes"))]

Georgia_Data_LONG_2014[,GIFT:=as.factor(GIFT)]
levels(Georgia_Data_LONG_2014$GIFT)[1] <- NA

### Save results

save(Georgia_Data_LONG_2014, file="Data/Georgia_Data_LONG_2014.Rdata")
```




#### Variable naming conventions

Note that the naming conventions associated with Georgia CRCT and EOCT data provided by the DOE and the naming conventions used by the SGP Package are different. The
[SGP Package](http://www.sgp.io) accommodates different state data naming conventions through the use of a meta-data lookup table
embedded within the [SGPstateData](https://github.com/CenterForAssessment/SGPstateData) Rdata object in the package. The variable name lookup table for 
Georgia is shown below with **names.provided** giving the state specific names, **names.sgp** the SGP Package specific names, **names.type** giving the type 
associated with the variable which is used within [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R) to construct 
group summaries, **names.info** providing meta-data associated with the variable, and **names.output** a Boolean indicator of whether variable should be used
with [```summarizeSGP```](https://github.com/CenterForAssessment/SGP/blob/master/R/summarizeSGP.R).

|names.provided|names.sgp|names.type|names.info|names.output|
|--------------|---------|----------|----------|------------|
VALID_CASE|VALID_CASE|individual_inclusion|Valid Case Identifier||
SUBJECT_CODE|CONTENT_AREA|content|Content area of assessment||
SCHOOL_YEAR|YEAR|time|Year (testing year) associated with record||
SR_SYSTEM_ID|DISTRICT_NUMBER|institution|District Number||
SCHOOL_NUMBER|SCHOOL_NUMBER|institution|Unique School Identifier created from SR_SCHOOL_ID and SR_SYSTEM_ID||
GRADE|GRADE|institution_level|Grade level of test taken except EOCT||
GRADE_REPORTED|GRADE_REPORTED|institution_level|Grade level of test taken or reported||
SCALE_SCORE|SCALE_SCORE|measure|Scale score||
PERFORMANCE_LEVEL|ACHIEVEMENT_LEVEL|measure|Achievement level associated with student score||
GTID|ID|individual|Unique student identifier||
LAST_NAME|LAST_NAME|other|LAST_NAME||
FIRST_NAME|FIRST_NAME|other|FIRST_NAME||
MIDDLE_NAME|MIDDLE_NAME|other|MIDDLE_NAME||
BIRTH_DATE|BIRTH_DATE|other|BIRTH_DATE||
RACE_CODE|RACE_CODE|demographic|Ethnicity/Race code|TRUE|
GENDER_CODE|GENDER_CODE|demographic|GENDER|TRUE|
ED|ED|demographic|Economically Disadvantaged indicator|TRUE|
SWD|SWD|demographic|Students with disabilities|TRUE|
LEP|LEP|demographic|LEP/ELL Students|TRUE|
MATCH_STATUS|MATCH_STATUS|other|Match Status||
ADMIN_INVALIDATION|ADMIN_INVALIDATION|other|Combination of TAR PTNA DNA and other invalidation indicators||
ADMINISTRATION_PERIOD|ADMINISTRATION_PERIOD|other|Administration time for EOC assessments||
YEAR_WITHIN|YEAR_WITHIN|other - time|Administrative time associated with record (integer)||
RETEST_INDICATOR|RETEST_INDICATOR|other|Indicator||
FIRST_OBSERVATION|FIRST_OBSERVATION|other - time|Indicator whether record is first observed for YEAR_WITHIN||
LAST_OBSERVATION|LAST_OBSERVATION|other - time|Indicator whether record is last observed for YEAR_WITHIN||
SCHOOL_ENROLLMENT_STATUS|SCHOOL_ENROLLMENT_STATUS|institution_inclusion|School inclusion/accountability indicator||
DISTRICT_ENROLLMENT_STATUS|DISTRICT_ENROLLMENT_STATUS|institution_inclusion|District inclusion/accountability indicator||
STATE_ENROLLMENT_STATUS|STATE_ENROLLMENT_STATUS|institution_inclusion|State inclusion/accountability indicator||

### Teacher - student linkage data

Note that these data were not available during the original data cleaning.  In future years it may be available at the same time, in which case the merging of instructor data into the SGP object (see [data summarization section](#merge-supplementary-instructor-data) below) can take place at the same time as the next step using the `updateSGP` function.  It may also be possible to conduct much of the data cleaning shown here in `SQL` rather than in `R`.

```R
###################################################################################
###
### Creation of Long Teacher Data files - December 2014
###
###################################################################################

### Load packages

require(SGP)
require(data.table)
require(plyr)

setwd('/home/avi/SGP_Projects/Georgia')

### Load data

my.col.classes <- c(rep("character", 26), "integer", "integer")

GA_INSTRUCTOR_2014 <- fread(
  "Data/Base_Files/2014_Teacher_SIMEX_SGP_multiple_Teachers.txt", sep="|", 
  header=TRUE, colClasses=my.col.classes)


### Clean up variable names

my.variable.names <- c("FISCAL_YEAR", 
  "DISTRICT_NUMBER", "DISTRICT_NAME", "SCHOOL_NUMBER", "SCHOOL_NAME", "TEACHER_NAME", "INSTRUCTOR_NUMBER", 
  "CONTENT_AREA", "CONTENT_AREA_DESC", "CONTENT_AREA_SECTION", 
  "STUDENT_NAME", "YEAR", "ID", "UNIQUE_ID", "GRADE", "ADMIN_TYPE", 
  "SCALE_SCORE", "ACHIEVEMENT_LEVEL", "SCALE_SCORE_PRIOR_1", "ACHIEVEMENT_LEVEL_PRIOR_1",
	"RACE_CODE", "GENDER_CODE", "ED", "SWD", "LEP", "Primaryfirst", "SGP_SIMEX", "SGP_SIMEX_BASELINE")

setnames(GA_INSTRUCTOR_2014, my.variable.names)


### Create INSTRUCTOR_FIRST_NAME and INSTRUCTOR_LAST_NAME

my.tmp <- strsplit(as.character(GA_INSTRUCTOR_2014$TEACHER_NAME), ",")
my.tmp.first_name <- factor(sapply(my.tmp, '[', 2))
levels(my.tmp.first_name) <- sapply(sapply(strsplit(levels(my.tmp.first_name), " "), '[', 2), capwords)
my.tmp.last_name <- factor(sapply(my.tmp, '[', 1))
levels(my.tmp.last_name) <- sapply(levels(my.tmp.last_name), capwords)
GA_INSTRUCTOR_2014[, INSTRUCTOR_FIRST_NAME := as.character(my.tmp.first_name)]
GA_INSTRUCTOR_2014[, INSTRUCTOR_LAST_NAME  := as.character(my.tmp.last_name)]


### Create YEAR_WITHIN Varaible

GA_INSTRUCTOR_2014[, YEAR_WITHIN := "Spring"]

table(GA_INSTRUCTOR_2014$CONTENT_AREA, GA_INSTRUCTOR_2014$CONTENT_AREA_DESC)
setnames(GA_INSTRUCTOR_2014, "CONTENT_AREA_DESC", "ADMIN_PERIOD")

GA_INSTRUCTOR_2014[which(ADMIN_PERIOD %in% c("Spring", "Winter")), YEAR_WITHIN := ADMIN_PERIOD]

GA_INSTRUCTOR_2014[, YEAR_WITHIN := as.factor(YEAR_WITHIN)]
levels(GA_INSTRUCTOR_2014$YEAR_WITHIN) <- c("2", "1")
GA_INSTRUCTOR_2014[, YEAR_WITHIN := as.character(YEAR_WITHIN)]

GA_INSTRUCTOR_2014[,INSTRUCTOR_ENROLLMENT_STATUS:=factor(1, levels=0:1, labels=c("Enrolled Instructor: No", "Enrolled Instructor: Yes"))]
GA_INSTRUCTOR_2014 <- GA_INSTRUCTOR_2014[, list(CONTENT_AREA, YEAR, YEAR_WITHIN, ID, DISTRICT_NUMBER, DISTRICT_NAME, SCHOOL_NUMBER, SCHOOL_NAME,  INSTRUCTOR_NUMBER, INSTRUCTOR_FIRST_NAME, INSTRUCTOR_LAST_NAME, INSTRUCTOR_ENROLLMENT_STATUS)]

###  Set up SCHOOL_NUMBER to match @Data

GA_INSTRUCTOR_2014$SCHOOL_NUMBER <- as.numeric(GA_INSTRUCTOR_2014$DISTRICT_NUMBER)*10000 + as.numeric(GA_INSTRUCTOR_2014$SCHOOL_NUMBER)
GA_INSTRUCTOR_2014[which(as.numeric(DISTRICT_NUMBER) > 1000), SCHOOL_NUMBER := as.numeric(DISTRICT_NUMBER)]
GA_INSTRUCTOR_2014[, SCHOOL_NUMBER := as.character(SCHOOL_NUMBER)]


### Remove duplicates

setkey(GA_INSTRUCTOR_2014, CONTENT_AREA, YEAR, YEAR_WITHIN, INSTRUCTOR_NUMBER, ID)
GA_INSTRUCTOR_2014 <- unique(GA_INSTRUCTOR_2014)
setkey(GA_INSTRUCTOR_2014, ID, CONTENT_AREA, YEAR)

GA_INSTRUCTOR_2014[, VALID_CASE := "VALID_CASE"]

### Save results
save(GA_INSTRUCTOR_2014, file="Data/Base_Files/GA_INSTRUCTOR_2013-14.Rdata")

```


#### The `prepareSGP` Step - Combining 2014 Data with Existing SGP Object

Once we have the cleaned and prepared data for the latest annual SGP analysis, we must now combine the new data into the existing SGP object.  In 2014 we accomplished this with a two step process using the `prepareSGP` function: first "preparing" a new, temporary SGP object from the 2014 data in order to format it properly, and then using the `rbind.fill` function from the `plyr` package to combine the two longitudinal data sets.

```R
###############################################################################################
###
###   Update the SGP object with the 2014 data
###
###############################################################################################

require(SGP)
require(plyr)

## Load the SGP object including up to 2013 Analyses
load('../Georgia_SGP.Rdata')

##  Run prepareSGP on the new data to format and rename the data appropriately
GA_2014 <- prepareSGP(Georgia_Data_LONG_2014)
sgp.key <- key(Georgia_SGP@Data)

##  Combine the two longitudinal data sets in @Data slots
Georgia_SGP@Data <- data.table(rbind.fill(Georgia_SGP@Data, GA_2014@Data), key=sgp.key)

##  Run prepareSGP one more time to ensure data readiness
Georgia_SGP <- prepareSGP(Georgia_SGP)

save(Georgia_SGP, file="Data/Georgia_SGP.Rdata")

```

Although this was accomplished using the two-step process, the `updateSGP` function could also be used with only the `prepareSGP` step specified.  This was attempted in 2014, but the function took almost an hour to complete.  However, upon review this was probably due to the default argument `save.intermediate.results=TRUE`.  If that argument is set to `FALSE` it would likely take much less time and accomplish the entire process in a single step:

```R
Georgia_SGP <- updateSGP(
  what_sgp_object=Georgia_SGP,
  with_sgp_data_LONG=Georgia_Data_LONG_2014,
  steps="prepareSGP",
  save.intermediate.results=FALSE)
```

Note that if the `INSTRUCTOR_NUMBER` data set is available at this time it can also be added using the `with_sgp_data_INSTRUCTOR_NUMBER=` argument to the code above.

