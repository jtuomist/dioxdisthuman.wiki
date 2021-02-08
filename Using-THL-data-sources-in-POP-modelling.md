# Data sources

Here we draft a hierarchical Bayesian model that uses the rich POP datasets of THL and connects them in a that facilitates estimation of many key parameters at the same time. Some of the main datasets include
* [KTL sarcoma study](http://en.opasnet.org/w/KTL_Sarcoma_study) contains ca. 1000 adult patients that went for either a sarcoma or appendectomy operation in Southern Finland during 1996 - 1999. Food frequency questionnaire (with a large set of fish-species-specific questions) was obtained from most patients. In addition, ca. 500 patients were measured for their PCDD/F and PCB concentrations from subcutaneous fat samples.
* [EU-kalat](http://en.opasnet.org/w/EU-kalat) 1-4 is a series of fish monitoring studies from mainly Baltic Sea but also from Finnish lakes between 1999? - 2015?. The fourth study is under planning in 2021. PCDD/Fs and PCBs were measured, and also organotin compounds, and...
* WHO mother's milk study is a series of studies performed between 1987 and 2015?. # mothers were recruited from Southern and Northern Finland and measured for PCDD/F and PCB concentrations. Also, a questionnaire about ...
* Laseri study contains blood samples from ## children. PCBs were measured and PCDD/Fs were estimated based on correlations with PCBs. The same children were followed and samples were collected between 5 and 20 years of age between 2005 and 2020 (still ongoing).
* The osprey study contains historical and fresh osprey eggs from Finland between 199? and 20??. As a predatory bird eating mostly fish, osprey may be a good indicator of water system pollution.

# Model structure

The model estimates congener-specific (PCDD/Fs and PCBs) parameters for several variables along the causal chain of POP exposure:
* Concentrations of POPs in various fish species (some species with few samples are merged with species that are not statistically different).
* Annual reductions of POPs in the environment. We assume constant reduction, as practically all samples are from post-peak era.
** Osprey egg study may bring insight into this estimation.
* Individual POP intakes of individuals with questionnaire data about fish intake. We may try to estimate frequency-specific weights for the alternatives in the fish questionnaire calibrated based on the measured POP concentrations in these individuals, but a guess is that we lack the statistical power. Then, simple author judgement is to derive individual fish consumption amounts (g/d) from the questionnaire answers.
* Intake-to-concentration factor is derived based on the estimated intake and respective concentration measurement. Although we have individual data about both (re KTL sarcoma study and maybe WHO mother's milk studies), we are mainly interested in the average factor.
** Although a more sophisticated kinetic model with half-lives and fat amounts can be developed, we may want to start simple.
* Mother-to-child factor is derived based on WHO mother's milk study and Laseri study with young children (5-year-olds). Individual pairs are not available, and elimination and dilution occur in children, but a decent estimates should be obtainable at population level.
* Age-specific dilution factor in children is important for assessing potential health impacts, which occur during a particular sensitive age window. This can be done based on Laseri study and repeated individual samples.
* Laseri data is also used to estimate correlations between the POP concentration (TEQ?) during a sensitive window with observed health status of the child. What health outcomes are available?
* Laseri data is used to estimate individual body weight and body fat amount trajectories by age. There are several measurements available that may be useful in this. Body weight, BMI, impedance,...?
** [Finnish growth curves](http://kasvukayrat.fi/etusivu/) are used as priors in individual trajectories.

# Model technique

The model will be written in R and the Bayesian part will use JAGS package. JAGS also requires a specific sampling software to be installed in the computer. A [previous model](https://github.com/jtuomist/dioxdisthuman/blob/master/Dioxboys_individual_rows.Rmd#L460) about POP estimates in Laseri children will be used as the starting point. 