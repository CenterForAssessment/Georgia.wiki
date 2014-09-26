### 2014 SGP Analyses

For the 2014 Georgia SGP analyses, we are following an analyses work flow established in previous years that includes the following 5 steps:

1. Create annual SGP configurations for EOCT analyses as well as the associated norm group preferences included in SGPstateData.
2. Create any baseline matrices and simex baseline coefficient matrices needed for new content areas sequences.
3. Conduct CRCT SGP Analyses.
4. Conduct EOCT SGP Analyses.
5. Export formatted data from Georgia_SGP object.


#### 1. Create annual SGP configurations.

Unlike CRCT analyses, EOCT analyses are specialized enough so that it is necessary to specify the analyses to be performed via a configuration.
For several years, configurations have been employed to conduct EOCT SGP analyses for Georgia. The configurations associated with the 2014 annual EOCT
SGP analyses are located in the Georgia Repo folder [SGP_CONFIG](https://github.com/CenterForAssessment/Georgia/tree/master/SGP_CONFIG/EOCT/2014). 
The configurations are broken up into four separate R scripts: [ELA](https://github.com/CenterForAssessment/Georgia/blob/master/SGP_CONFIG/EOCT/2014/ELA.R), 
[MATHEMATICS](https://github.com/CenterForAssessment/Georgia/blob/master/SGP_CONFIG/EOCT/2014/MATHEMATICS.R), 
[SCIENCE](https://github.com/CenterForAssessment/Georgia/blob/master/SGP_CONFIG/EOCT/2014/SCIENCE.R), and 
[SOCIAL_STUDIES](https://github.com/CenterForAssessment/Georgia/blob/master/SGP_CONFIG/EOCT/2014/SOCIAL_STUDIES.R).

For Mathematics II, for example, the following is the list of configurations used to defined the 2014 SGP analyses.
Each configuration specifies a set of parameters that defines the norm group of students to be examined.

* sgp.content.areas: A content area progression that specifies the content areas to be looked at
* sgp.panel.years: A year progression associated with the content area progression (sgp.content.areas) provided in the configuration
* sgp.grade.sequences: A grade progression associated with the content area progression and year progression provided in the configuration. EOCT stands for End Of Course Test.
* sgp.panel.years.within: A vector of same length as the year progression (sgp.panel.years) indicating what observation is to be used for the individual student (when multiple observations exist)
* sgp.exact.grade.progression: A Boolean argument (set to TRUE) indicating whether to run the EXACT configuration as written.
* sgp.calculate.simex: A Boolean argument indicating whether Simex adjustment analyses should be run as part of the analysis for this configuration.
* sgp.norm.group.preference: Because a student can be analyzed by more than one configuration, this argument provides a ranking specifying which SGP is preferable for being matched with the student.


```R
### Mathematics II

MATHEMATICS_II_2014.config <- list(
	MATHEMATICS_II.2014 = list( #32
		sgp.content.areas=c('MATHEMATICS_I', 'MATHEMATICS_II'),
		sgp.panel.years=c('2012', '2014'),
		sgp.grade.sequences=list(c('EOCT', 'EOCT')),
		sgp.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.exact.grade.progression=TRUE,
		sgp.calculate.simex=TRUE,
		sgp.norm.group.preference=4),
	MATHEMATICS_II.2014 = list( #33
		sgp.content.areas=c('MATHEMATICS', 'MATHEMATICS_I', 'MATHEMATICS_II'),
		sgp.panel.years=c('2011', '2012', '2014'),
		sgp.grade.sequences=list(c('8', 'EOCT', 'EOCT')),
		sgp.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.exact.grade.progression=TRUE,
		sgp.calculate.simex=TRUE,
		sgp.norm.group.preference=3),
	MATHEMATICS_II.2014 = list( #34
		sgp.content.areas=c('MATHEMATICS_I', 'MATHEMATICS_II'),
		sgp.panel.years=c('2013', '2014'),
		sgp.grade.sequences=list(c('EOCT', 'EOCT')),
		sgp.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.exact.grade.progression=TRUE,
		sgp.calculate.simex=TRUE,
		sgp.norm.group.preference=2),
	MATHEMATICS_II.2014 = list( #35
		sgp.content.areas=c('MATHEMATICS_II', 'MATHEMATICS_II'),
		sgp.panel.years=c('2013', '2014'),
		sgp.grade.sequences=list(c('EOCT', 'EOCT')),
		sgp.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.exact.grade.progression=TRUE,
		sgp.calculate.simex=TRUE,
		sgp.norm.group.preference=1)#,
	# MATHEMATICS_II.2014 = list( #36  - Too few kids ( ~ 400 )
		# sgp.content.areas=c('MATHEMATICS_II', 'MATHEMATICS_II'),
		# sgp.panel.years=c('2014', '2014'),
		# sgp.grade.sequences=list(c('EOCT', 'EOCT')),
		# sgp.panel.years.within=c('FIRST_OBSERVATION', 'LAST_OBSERVATION'),
		# sgp.exact.grade.progression=TRUE,
		# sgp.norm.group.preference=0)
) ### END MATHEMATICS_II_2014.config
```

Configurations are R scripts that are sourced as part of the larger SGP analysis to be discussed later. 
In addition, the **SGPstateData** needs to be updated with the norm group preference embedded within the configurations.
To do this, an Rdata object needs to be constructed that is embedded within SGPstateData (either manually or included in the package
build itself). To create the Rdata object with the norm groups preferences utilize/source the R script 
[configToSGPNormGroup.R](https://github.com/CenterForAssessment/Georgia/blob/master/SGP_CONFIG/configToSGPNormGroup.R) in the 
[SGP_CONFIG](https://github.com/CenterForAssessment/Georgia/tree/master/SGP_CONFIG/EOCT/2014) folder as follows:

```
source("configToSGPNormGroup.R")
```

This creates the Rdata object [GA_SGP_Norm_Group_Preference.Rdata)](https://github.com/CenterForAssessment/Georgia/blob/master/SGP_CONFIG/GA_SGP_Norm_Group_Preference.Rdata)
containing the norm group preferences (the *GA_SGP_Norm_Group_Preference* object is just a data.frame/data.table containing information about what the rank ordering of
the configurations are in terms of preference). 

The GA_SGP_Norm_Group_Preference can either be embedded into **SGPstateData** manually (see Step 4 below) or submitted to the 
[SGP Package maintainers](https://github.com/CenterForAssessment/SGP#contributors) for inclusion in the package so that it is contained in **SGPstateData** when the package is loaded.


#### 2. Create baseline and simex baseline coefficient matrices.

For the 2014 CRCT & EOCT Georgia will employ baseline referenced and simex adjusted baseline referenced SGPs. For most grade and content area analyses the coefficient matrices
required to produce these results were produced prior to 2014. The following script creates baseline matrices for content areas and cohorts with adequate data or adequate
case as well as baseline matrices for simex adjusted SGPs. 

```R
####################################################################
###
### R Script to create Baseline and Simex Adjusted Baseline Matrices
### for 2014 Georgia Analyses
###
####################################################################

### Load SGP Package

require(SGP)


### Load Data

load("Data/Georgia_SGP.Rdata")

Georgia_Baseline_Matrices <- Georgia_SGP@SGP$Coefficient_Matrices[grep("BASELINE", names(Georgia_SGP@SGP$Coefficient_Matrices))]
Georgia_SGP@SGP$Coefficient_Matrices <- Georgia_SGP@SGP$Coefficient_Matrices[-grep("BASELINE", names(Georgia_SGP@SGP$Coefficient_Matrices))]
 
### GRADE_9_LIT

my.baseline.config <- list(
	list(  # 7,584 students #1
		sgp.baseline.content.areas=c('ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		# sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012', '2013'), #9503
		sgp.baseline.grade.sequences=c(8,8, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 3)),
	list(  # 4,399 students #2
		sgp.baseline.content.areas=c('ELA', 'READING', 'ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		# sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012', '2013'), # 6149
		sgp.baseline.grade.sequences=c(7,7, 8,8, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1, 0, 3)),

	list(  # 4,882 students #7
		sgp.baseline.content.areas=c('ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		# sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012', '2013'), #6434
		sgp.baseline.grade.sequences=c(7,7, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1)),
	list(  # 3,813 students #8
		sgp.baseline.content.areas=c('ELA', 'READING', 'ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		# sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012', '2013'), #5293
		sgp.baseline.grade.sequences=c(6,6, 7,7, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1, 0, 1))) # Continuous NO 8th grade ELA/Reading

GA_GRADE_9_LIT_Baseline_Matrices <- baselineSGP(
	Georgia_SGP,
	sgp.baseline.config=my.baseline.config,
	sgp.percentiles.baseline.max.order=4,  ## NOTE Change here
	return.matrices.only=TRUE,
	calculate.baseline.sgps=FALSE,
	goodness.of.fit.print=FALSE,
	parallel.config=list(
		BACKEND="PARALLEL",
		WORKERS=list(TAUS=20)))

for (i in 1:length(GA_GRADE_9_LIT_Baseline_Matrices[[1]])) {
	print(paste(GA_GRADE_9_LIT_Baseline_Matrices[[1]][[i]]@Version$Matrix_Information$N,
	GA_GRADE_9_LIT_Baseline_Matrices[[1]][[i]]@Version$Date_Prepared,
	GA_GRADE_9_LIT_Baseline_Matrices[[1]][[i]]@Grade_Progression,
	GA_GRADE_9_LIT_Baseline_Matrices[[1]][[i]]@Content_Areas,
	GA_GRADE_9_LIT_Baseline_Matrices[[1]][[i]]@Time_Lags[[1]], "\n", sep=", "))
}


### AMERICAN_LIT 

my.baseline.config <- list(
	list(  # 19,722 students #11
		sgp.baseline.content.areas=c('GRADE_9_LIT', 'AMERICAN_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		# sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=3), # skip 2 years

	list(  # 11,293 students #12
		sgp.baseline.content.areas=c('ELA', 'READING', 'GRADE_9_LIT', 'AMERICAN_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		# sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c(8,8, 'EOCT', 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1, 3))) # skip 2 years
				
				
GA_AMERICAN_LIT_Baseline_Matrices <- baselineSGP(
	Georgia_SGP,
	sgp.baseline.config=my.baseline.config,
	sgp.percentiles.baseline.max.order=3,  ## NOTE Change here
	return.matrices.only=TRUE,
	calculate.baseline.sgps=FALSE,
	goodness.of.fit.print=FALSE,
	parallel.config=list(
		BACKEND="PARALLEL",
		WORKERS=list(TAUS=20)))

for (i in 1:length(GA_AMERICAN_LIT_Baseline_Matrices[[1]])) {
	print(paste(GA_AMERICAN_LIT_Baseline_Matrices[[1]][[i]]@Version$Matrix_Information$N,
	GA_AMERICAN_LIT_Baseline_Matrices[[1]][[i]]@Version$Date_Prepared,
	GA_AMERICAN_LIT_Baseline_Matrices[[1]][[i]]@Grade_Progression,
	GA_AMERICAN_LIT_Baseline_Matrices[[1]][[i]]@Content_Areas,
	GA_AMERICAN_LIT_Baseline_Matrices[[1]][[i]]@Time_Lags[[1]], "\n", sep=", "))
}


###  US History

my.baseline.config <- list(
	list(  # 11,507 students #62
		sgp.baseline.content.areas=c('SOCIAL_STUDIES', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('8', 'EOCT'),
		sgp.baseline.grade.sequences.lags=4,
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION')),

	###  Only have 7th grade as of 2010, so could do 1 year skip with 1 cohort (2 if add in 2014 data)
	# list(  #  students #64
		# sgp.baseline.content.areas=c('SOCIAL_STUDIES', 'SOCIAL_STUDIES', 'US_HISTORY'),
		# sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		# sgp.baseline.grade.sequences=c('7', '8', 'EOCT'),
		# sgp.baseline.grade.sequences.lags=c(1,3),
		# sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION')),
	# list(  #  students #66
		# sgp.baseline.content.areas=c('SOCIAL_STUDIES', 'SOCIAL_STUDIES', 'US_HISTORY'),
		# sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		# sgp.baseline.grade.sequences=c('7', '8', 'EOCT'),
		# sgp.baseline.grade.sequences.lags=c(1,2),
		# sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION')),

	list(  # 15,155 students #67
		sgp.baseline.content.areas=c('ECONOMICS', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.grade.sequences.lags=1,
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION')),
	# list(  # 924 students #68
		# sgp.baseline.content.areas=c('SOCIAL_STUDIES', 'ECONOMICS', 'US_HISTORY'),
		# sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		# sgp.baseline.grade.sequences=c('8', 'EOCT', 'EOCT'),
		# sgp.baseline.grade.sequences.lags=c(1,1),
		# sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION')),
	list(  # 5,938 students #69
		sgp.baseline.content.areas=c('ECONOMICS', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.grade.sequences.lags=2,
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION')),
	# list(  # 3,483 students #70 - REMOVE this is the only US Hist progression that works with TWO priors
		# sgp.baseline.content.areas=c('SOCIAL_STUDIES', 'ECONOMICS', 'US_HISTORY'),
		# sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		# sgp.baseline.grade.sequences=c('8', 'EOCT', 'EOCT'),
		# sgp.baseline.grade.sequences.lags=c(1,2),
		# sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION')),

	list(  # 12,060 students #73
		sgp.baseline.content.areas=c('ECONOMICS', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.grade.sequences.lags=0,
		sgp.baseline.panel.years.within=c('FIRST_OBSERVATION', 'LAST_OBSERVATION')))
		# sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION'))) # 10932

GA_USHIST_Baseline_Matrices <- baselineSGP(
	Georgia_SGP,
	sgp.baseline.config=my.baseline.config,
	sgp.percentiles.baseline.max.order=1,
	return.matrices.only=TRUE,
	calculate.baseline.sgps=FALSE,
	goodness.of.fit.print=FALSE,
	parallel.config=list(
		BACKEND="PARALLEL",
		WORKERS=list(TAUS=20)))


for (i in 1:length(GA_USHIST_Baseline_Matrices[[1]])) {
	print(paste(GA_USHIST_Baseline_Matrices[[1]][[i]]@Version$Matrix_Information$N,
	GA_USHIST_Baseline_Matrices[[1]][[i]]@Version$Date_Prepared,
	GA_USHIST_Baseline_Matrices[[1]][[i]]@Grade_Progression,
	GA_USHIST_Baseline_Matrices[[1]][[i]]@Content_Areas,
	GA_USHIST_Baseline_Matrices[[1]][[i]]@Time_Lags[[1]], "\n", sep=", "))
}


Georgia_Baseline_Matrices[["AMERICAN_LIT.BASELINE"]] <- c(Georgia_Baseline_Matrices[["AMERICAN_LIT.BASELINE"]], GA_AMERICAN_LIT_Baseline_Matrices[["AMERICAN_LIT.BASELINE"]])
Georgia_Baseline_Matrices[["GRADE_9_LIT.BASELINE"]] <- c(Georgia_Baseline_Matrices[["GRADE_9_LIT.BASELINE"]], GA_GRADE_9_LIT_Baseline_Matrices[["GRADE_9_LIT.BASELINE"]])
Georgia_Baseline_Matrices[["US_HISTORY.BASELINE"]] <- c(Georgia_Baseline_Matrices[["US_HISTORY.BASELINE"]], GA_USHIST_Baseline_Matrices[["US_HISTORY.BASELINE"]])

save(Georgia_Baseline_Matrices, file="Georgia_Baseline_Matrices.Rdata")


###################################################################################################
###
###   Georgia Baseline SIMEX matrix calculation
###
###################################################################################################

SGPstateData[["GA"]][["Baseline_splineMatrix"]][["Coefficient_Matrices"]] <- 
  SGPstateData[["GA"]][["Baseline_splineMatrix"]][["Coefficient_Matrices"]][-grep("BASELINE.SIMEX", names(SGPstateData[["GA"]][["Baseline_splineMatrix"]][["Coefficient_Matrices"]]))]

### GRADE_9_LIT

my.baseline.config <- list(
	list(  # 7,584 students #1
		sgp.baseline.content.areas=c('ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		sgp.baseline.grade.sequences=c(8,8, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 3)),
	list(  # 4,399 students #2
		sgp.baseline.content.areas=c('ELA', 'READING', 'ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		sgp.baseline.grade.sequences=c(7,7, 8,8, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1, 0, 3)),

	list(  # 4,882 students #7
		sgp.baseline.content.areas=c('ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		sgp.baseline.grade.sequences=c(7,7, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1)),
	list(  # 3,813 students #8
		sgp.baseline.content.areas=c('ELA', 'READING', 'ELA', 'READING', 'GRADE_9_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		sgp.baseline.grade.sequences=c(6,6, 7,7, 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1, 0, 1))) # Continuous NO 8th grade ELA/Reading


	GA_GRADE_9_LIT_SIMEX_Baseline_Matrices <- baselineSGP(
		Georgia_SGP,
		sgp.baseline.config=my.baseline.config,
		sgp.percentiles.baseline.max.order=4,  ## NOTE Change here
		return.matrices.only=TRUE,
		calculate.baseline.sgps=FALSE,
		calculate.baseline.simex=TRUE,
		goodness.of.fit.print=FALSE,
		parallel.config=list(BACKEND="PARALLEL", WORKERS=list(SIMEX=25)))
	

### AMERICAN_LIT 

my.baseline.config <- list(
	list(  # 19,722 students #11
		sgp.baseline.content.areas=c('GRADE_9_LIT', 'AMERICAN_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=3), # skip 2 years

	list(  # 11,293 students #12
		sgp.baseline.content.areas=c('ELA', 'READING', 'GRADE_9_LIT', 'AMERICAN_LIT'),
		sgp.baseline.panel.years=c('2007', '2008', '2009', '2010', '2011', '2012'),
		sgp.baseline.grade.sequences=c(8,8, 'EOCT', 'EOCT'),
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'LAST_OBSERVATION', 'LAST_OBSERVATION', 'FIRST_OBSERVATION'),
		sgp.baseline.grade.sequences.lags=c(0, 1, 3))) # skip 2 years
						
	GA_AMERICAN_LIT_SIMEX_Baseline_Matrices <- baselineSGP(
		Georgia_SGP,
		sgp.baseline.config=my.baseline.config,
		sgp.percentiles.baseline.max.order=3,  ## NOTE Change here
		return.matrices.only=TRUE,
		calculate.baseline.sgps=FALSE,
		calculate.baseline.simex=TRUE,
		goodness.of.fit.print=FALSE,
		parallel.config=list(BACKEND="PARALLEL", WORKERS=list(SIMEX=25))) #16


###  US History

my.baseline.config <- list(
	list(  # 11,507 students #62
		sgp.baseline.content.areas=c('SOCIAL_STUDIES', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('8', 'EOCT'),
		sgp.baseline.grade.sequences.lags=4,
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION')),

	list(  # 15,155 students #67
		sgp.baseline.content.areas=c('ECONOMICS', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.grade.sequences.lags=1,
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION')),
	list(  # 5,938 students #69
		sgp.baseline.content.areas=c('ECONOMICS', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.grade.sequences.lags=2,
		sgp.baseline.panel.years.within=c('LAST_OBSERVATION', 'FIRST_OBSERVATION')),

	list(  # 12,060 students #73
		sgp.baseline.content.areas=c('ECONOMICS', 'US_HISTORY'),
		sgp.baseline.panel.years=c('2008', '2009', '2010', '2011', '2012', '2013'),
		sgp.baseline.grade.sequences=c('EOCT', 'EOCT'),
		sgp.baseline.grade.sequences.lags=0,
		sgp.baseline.panel.years.within=c('FIRST_OBSERVATION', 'LAST_OBSERVATION')))

	GA_USHIST_SIMEX_Baseline_Matrices <- baselineSGP(
		Georgia_SGP,
		sgp.baseline.config=my.baseline.config,
		sgp.percentiles.baseline.max.order=1,
		return.matrices.only=TRUE,
		calculate.baseline.sgps=FALSE,
		calculate.baseline.simex=TRUE,
		goodness.of.fit.print=FALSE,
		parallel.config=list(BACKEND="PARALLEL", WORKERS=list(SIMEX=25)))

Georgia_SIMEX_Baseline_Matrices <- Georgia_Baseline_Matrices[grep("BASELINE.SIMEX", names(Georgia_Baseline_Matrices))]
Georgia_Baseline_Matrices <- Georgia_Baseline_Matrices[-grep("BASELINE.SIMEX", names(Georgia_Baseline_Matrices))]

Tmp_SIMEX_Baseline_Matrices <- c(GA_GRADE_9_LIT_SIMEX_Baseline_Matrices, GA_AMERICAN_LIT_SIMEX_Baseline_Matrices, GA_USHIST_SIMEX_Baseline_Matrices)
SIMEX_Baseline_Matrices <- SGP:::mergeSGP(list(Coefficient_Matrices= Georgia_SIMEX_Baseline_Matrices), list(Coefficient_Matrices= Tmp_SIMEX_Baseline_Matrices))

SIMEX_Baseline_Matrices$Coefficient_Matrices$GRADE_9_LIT.BASELINE.SIMEX[[2]][[1]][[101]]@Version

Georgia_Baseline_Matrices <- c(Georgia_Baseline_Matrices, SIMEX_Baseline_Matrices$Coefficient_Matrices)

save(Georgia_Baseline_Matrices, file="Georgia_Baseline_Matrices.Rdata")
```




#### 3. Conduct CRCT SGP Analyses.

```R
#########################################################
###
### Calculate SGPs for Georgia - 2014
###
##########################################################

### Load SGP Package

require(SGP)

### Load Georgia SGP object

load("Data/Georgia_SGP.Rdata")
load('Data/Georgia_Baseline_Matrices.Rdata' )


### AnalyzeSGP : Grade level CRCT tests

SGPstateData[["GA"]][["Baseline_splineMatrix"]][["Coefficient_Matrices"]] <- Georgia_Baseline_Matrices

Georgia_SGP <- analyzeSGP(
			Georgia_SGP,
			years='2014',
			content_areas=c("ELA", "READING", "MATHEMATICS", "SOCIAL_STUDIES"), # "SCIENCE" is produced in SGP_Config
			sgp.percentiles=TRUE,
			sgp.projections=TRUE,
			sgp.projections.lagged=TRUE,
			sgp.percentiles.baseline=TRUE,
			sgp.projections.baseline=TRUE,
			sgp.projections.lagged.baseline=TRUE,
			simulate.sgps=TRUE,
			calculate.simex=NULL, # TRUE or NULL (not FALSE!) - NULL now to avoid creating (unnecessary) Cohort referenced SIMEX
			calculate.simex.baseline=TRUE, # TRUE or NULL (not FALSE!)
			goodness.of.fit.print=FALSE, # Print all out once after running EOCTs
			parallel.config=list(BACKEND="PARALLEL", WORKERS=list(PERCENTILES=12, BASELINE_PERCENTILES=12, PROJECTIONS=6, LAGGED_PROJECTIONS=6))) #TAUS=25, SIMEX=5

### Save Results

#save(Georgia_SGP, file="Data/Georgia_SGP.Rdata")
```

#### 4. Conduct EOCT SGP Analyses.

```R
#########################################################
###
### Calculate EOCT SGPs for Georgia for 2014
###
##########################################################

### Load SGP Package

require(SGP)


### Load Georgia SGP object

load("Data/Georgia_SGP.Rdata")

### Load EOCT configurations
require(SGP)
setwd('/media/Data/Dropbox/Github_Repos/Projects/Georgia')

source("SGP_CONFIG/EOCT/2014/ELA.R")
source("SGP_CONFIG/EOCT/2014/SCIENCE.R")
source("SGP_CONFIG/EOCT/2014/SOCIAL_STUDIES.R")

source("SGP_CONFIG/EOCT/2014/MATHEMATICS.R")

####################################################################################
###
### EOCT Analyses
###
####################################################################################

###
###		Cohort referenced EOCT content areas - run seperate to keep SIMEX production limited to "official" version
###

GA_EOCT.config <- c(
		ANALYTIC_GEOMETRY_2014.config,
		COORDINATE_ALGEBRA_2014.config,
		MATHEMATICS_II_2014.config)

Georgia_SGP <- analyzeSGP(
		Georgia_SGP,
		sgp.config=GA_EOCT.config,
		sgp.percentiles=TRUE,
		sgp.projections= TRUE,
		sgp.projections.lagged= TRUE,
		sgp.percentiles.baseline= FALSE,
		sgp.projections.baseline= FALSE,
		sgp.projections.lagged.baseline=FALSE,
		simulate.sgps = FALSE,
		# calculate.sgps = FALSE,
		# sgp.use.my.coefficient.matrices = TRUE,
		# goodness.of.fit.print=FALSE,
		calculate.simex = TRUE,
		parallel.config=list(BACKEND='PARALLEL', WORKERS=list(SIMEX=15, TAUS=15)))


###
###		BASELINE SGPs
###

GA_EOCT.config <- c(
		AMERICAN_LIT_2014.config,
		BIOLOGY_2014.config,
		ECONOMICS_2014.config,
		GRADE_9_LIT_2014.config,
		PHYSICAL_SCIENCE_2014.config,
		US_HISTORY_2014.config)

# load('/home/avi/Georgia_Baseline_Matrices.Rdata' )
SGPstateData[["GA"]][["Baseline_splineMatrix"]][["Coefficient_Matrices"]] <- Georgia_Baseline_Matrices

### Replace original baseline matrices with updated matrices (original + additional US Hist and ELA progressions)
Georgia_SGP@SGP$Coefficient_Matrices <- Georgia_SGP@SGP$Coefficient_Matrices[-grep("BASELINE", names(Georgia_SGP@SGP$Coefficient_Matrices))]
# Georgia_SGP@SGP$Coefficient_Matrices <- c(Georgia_SGP@SGP$Coefficient_Matrices, Georgia_Baseline_Matrices)

setwd('/media/Data/Dropbox')

### analyzeSGP

Georgia_SGP <- analyzeSGP(
		Georgia_SGP,
		sgp.config=GA_EOCT.config,
		sgp.percentiles= FALSE,
		sgp.projections=FALSE,
		sgp.projections.lagged=FALSE,
		sgp.percentiles.baseline=TRUE,
		sgp.projections.baseline= TRUE,
		sgp.projections.lagged.baseline= TRUE,
		simulate.sgps = FALSE,
		calculate.simex.baseline = TRUE,
		goodness.of.fit.print=FALSE,
		# parallel.config=list(BACKEND='PARALLEL', WORKERS=list(SIMEX=12)))
		parallel.config=list(BACKEND="PARALLEL", WORKERS=list(BASELINE_PERCENTILES=6, PROJECTIONS=3, LAGGED_PROJECTIONS=2)))

save(Georgia_SGP, file="Georgia_SGP.Rdata")

### combineSGP

Georgia_SGP <- combineSGP(Georgia_SGP, years='2014')

### Save results
save(Georgia_SGP, file="Georgia_SGP.Rdata")


### summarizeSGP (Produces aggregate tables)

Georgia_SGP <- summarizeSGP(Georgia_SGP, parallel.config=list(BACKEND="PARALLEL", WORKERS=list(SUMMARY=20)))


### outputSGP

outputSGP(Georgia_SGP, output.type=c("LONG_Data", "LONG_FINAL_YEAR_Data"))


### Save results

save(Georgia_SGP, file="Data/Georgia_SGP.Rdata")
```






#### 5. Export formatted data from Georgia_SGP object.

```R
```


