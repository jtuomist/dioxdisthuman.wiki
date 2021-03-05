# Data sources

Here we draft a hierarchical Bayesian model that uses the rich POP datasets of THL and connects them in a way that facilitates estimation of many key parameters at the same time. Some of the main datasets include
* [KTL sarcoma study](http://en.opasnet.org/w/KTL_Sarcoma_study) contains ca. 1000 adult patients that went for either a sarcoma or appendectomy operation in Southern Finland during 1996 - 1999. Food frequency questionnaire (with a large set of fish-species-specific questions) was obtained from most patients. In addition, ca. 500 patients were measured for their PCDD/F and PCB concentrations from subcutaneous fat samples.
* [EU-kalat](http://en.opasnet.org/w/EU-kalat) 1-4 is a series of fish monitoring studies from mainly Baltic Sea but also from Finnish lakes between 1999? - 2015?. The fourth study is under planning in 2021. PCDD/Fs and PCBs were measured, and also organotin compounds, and...
* WHO mother's milk study is a series of studies performed between 1987 and 2015?. # mothers were recruited from Southern and Northern Finland and measured for PCDD/F and PCB concentrations. Also, a questionnaire about ...
* LASERI study contains POP concentrations from 1301 children in 1980 and 1277 adults in 2001. For 1259 participants both childhood and aduldhood concentrations available. The children were ages 3-18 years of age in 1980, and have been  subsequently followed up in 1983, 1986, 1989, 1992, 2001, 2007, 2011 and 2020. FFQ data including fish consumption available from 2007. Some adiposity measures are available from all follow-up studies. 
Information on breastfeeding is available (has the participant themselves been breastfed and for how long). Birth register data on participants' pregnancies available. 
* The osprey study contains historical and fresh osprey eggs from Finland between 199? and 20??. As a predatory bird eating mostly fish, osprey may be a good indicator of water system pollution.

# Model structure

The model estimates congener-specific (PCDD/Fs and PCBs) parameters for several variables along the causal chain of POP exposure:
* Concentrations of POPs in various fish species (some species with few samples are merged with species that are not statistically different).
* Annual reductions of POPs in the environment. We assume constant reduction, as practically all samples are from post-peak era.
  * Osprey egg study may bring insight into this estimation.
* Individual POP intakes of individuals with questionnaire data about fish intake. We may try to estimate frequency-specific weights for the alternatives in the fish questionnaire calibrated based on the measured POP concentrations in these individuals, but a guess is that we lack the statistical power. Then, simple author judgement is to derive individual fish consumption amounts (g/d) from the questionnaire answers.
* Intake-to-concentration factor is derived based on the estimated intake and respective concentration measurement. Although we have individual data about both (re KTL sarcoma study and maybe WHO mother's milk studies), we are mainly interested in the average factor.
  * Although a more sophisticated kinetic model with half-lives and fat amounts can be developed, we may want to start simple.
* Mother-to-child factor is derived based on WHO mother's milk study and Laseri study with young children. Individual pairs are not available, and elimination and dilution occur in children, but a decent estimates should be obtainable at population level. For the Laseri participants, information 
on breastfeeding has been collected in a retrospective questionnaire in the beginning of the study, when the children were 3-18 years of age. 
* Age-specific dilution factor in children is important for assessing potential health impacts, which occur during a particular sensitive age window. This can be done based on Laseri study and repeated individual samples.
* Laseri data is also used to estimate correlations between the POP concentration (TEQ?) during a sensitive window with observed health status of the child. What health outcomes are available? Register data on disease and medications, obesity, metabolic syndrome, diabetes, etc. 
* Laseri data is used to estimate individual body weight and body fat amount trajectories by age. There are several measurements available that may be useful in this. Available body weight and fat measurements: 
  * Body weight and BMI: all measurement points
  * Impedance/fat%: subsample in 2001
  * Waist: 1989 onwards
  * Skinfolds: 1980-1992
  * Leptin: 1980-2001 (has been used to derive combinations of waist/height and leptin, correlates with body fat. )
  * [Finnish growth curves](http://kasvukayrat.fi/etusivu/) are used as priors in individual trajectories.

## Concentration distributions

We estimate concentration distributions of congeners with a lot of measurements below the level of quantification (LOQ). There are two typical approaches, but we attempt something more realistic. The upper-bound approach assumes that if the value cannot be quantified, it equals the quantification limit. The lower-bound approach assumes that the concentration is zero. These are clearly extreme assumptions and produce strange anomalies, which become visible e.g. if you attempt to plot concentration distributions on a log scale.

Our approach assumes that 1) the log-SDs of different congeners are close to each other, 2) the fraction of quantifiable samples truthfully represents the fraction of the concentration distribution that is above the LOQ and 3) the congener profiles of an individual resemble each other, i.e. if other concentrations are high, the unknown concentration is close to LOQ and is they are low, it is closer to zero.

The three assumptions are operationalised as follows. 1) We describe a hyperprior for all POP log-SDs, like a generic  estimate. This is used to describe the congener-specific log-SDs. 2) In JAGS, there is a specific function for truncated distributions. It may directly help to write the code. If that does not work out, we define a distribution of LOQ% using log-SD, log-mean and an error term. Not yet sure how this should be defined mathematically. We may need a combination of a truncated distribution (the actual concentration that was <LOQ follows a multinomial normal distribution with other congeners but must remain <LOQ).

3) In previous models we have seen that because congener concentrations are correlated, also the concentration means are correlated across realisations. However, it is not clear what is the exact mathematical interpretation here, because the correlation is seen between different realisations. If we then pick one realisation and sample congener concentrations in a population, are those correlated across individuals? Probably not. In any case, there is mvnorm function available that describes a multinomial normal distribution. So it describes situations that we need.

Use log-converted concentrations and describe them as multinomial normal distribution.

# Modelling technique

The model [Laseri trajectories](https://github.com/jtuomist/dioxdisthuman/blob/master/laseri_trajectories.Rmd) will be written in R and the Bayesian part will use JAGS package. JAGS also requires a specific sampling software to be installed on the computer. A [previous model](https://github.com/jtuomist/dioxdisthuman/blob/master/Dioxboys_individual_rows.Rmd#L460) about POP estimates in Laseri children and [another model](https://github.com/jtuomist/dioxdistfish/blob/master/dioxin_predictions_fish.Rmd) at dioxdistfish repository will be used as examples in the development. 

The code will be written at Github dioxdisthuman repository for good modelling practice, version control, and archiving. All participating researchers will install and learn Git. Git issues will be used as the primary place for discussing the analysis.

All data will be preprocessed from the original files with a code that is also stored at dioxdisthuman. The resulting preprocessed data will be stored in one of the two places depending on the sensitivity: 
* Opasnet (this requires the OpasnetUtils package) or another open repository for 
  * full EU-kalat data,
  * KTL sarcoma study: individual POP profiles without any personal data,
  * WHO mother's milk studies: individual POP profiles without any personal data?,
  * Laseri study: individual POP profiles without any personal data?,
  * full osprey egg data.
* THL [pubhealth database](https://github.com/jtuomist/dioxdisthuman/blob/master/Dioxboys_individual_rows.Rmd#L173) and its envhealth schema for personal data. This requires the thlConnect package.
  * KTL sarcoma data about questionnaires and other individual data,
  * WHO mother's milk study with individual data,
  * Laseri study with individual data.

# Data structure

This section describes the data structure to be used. 

## KTL sarcoma study

The [variables in the full data](http://en.opasnet.org/w/KTL_Sarcoma_study#Data_management) are listed openly, but the data itself is not openly available. Only the POP concentrations (pg/g fat) are for these compounds: 
D1234678 
F1234678
F1234789
HD123478
HD123678
HD123789
HF123478
HF123678
HF123789
HF234678
OCDD
OCDF
PD12378
PF12378
PF23478
TCDD2378
TCDF2378
toxsum
WHOTEQ
There are more congeners that were analysed, but that data needs to be preprocessed first.

## EU-kalat

At the moment, only EU-kalat3 has been preprocessed and is available. It has the following variables available:
THL_code
Matrix
POP
Fish_species
Catch_site
Catch_location
Catch_date
Catch_season
Catch_square
N_individuals
Sample_type
Length_mean_mm
Weight_mean_g
Sex
Age
Fat_percentage
Dry_matter_percentage
POP_concentration

The available POPs include:
2378TCDD
12378PeCDD
123478HCDD
123678HCDD
123789HCDD
1234678HpCDD
OCDD
2378TCDF
12378PeCDF
23478PeCDF
123478HCDF
123678HCDF
123789HCDF
234678HCDF
1234678HpCDF
1234789HpCDF
OCDF
CoPCB77
CoPCB81
CoPCB126
CoPCB169
PCB18
PCB28.31
PCB33
PCB47
PCB49
PCB51
PCB52
PCB60
PCB66
PCB74
PCB99
PCB101
PCB105
PCB110
PCB114
PCB118
PCB122
PCB123
PCB128
PCB138
PCB141
PCB153
PCB156
PCB157
PCB167
PCB170
PCB180
PCB183
PCB187
PCB189
PCB194
PCB206
PCB209
BDE28
BDE47
BDE66
BDE71
BDE75
BDE77
BDE85
BDE99
BDE100
BDE119
BDE138
BDE153
BDE154
BDE183
BDE209
PBB153
PFOS
PFOA
MBT
DBT
TBT
MPhT
DPhT
TPhT
DOT
