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

```R
```

#### 3. Conduct CRCT SGP Analyses.

```R
```

#### 4. Conduct EOCT SGP Analyses.

```R
```

#### 5. Export formatted data from Georgia_SGP object.

```R
```


