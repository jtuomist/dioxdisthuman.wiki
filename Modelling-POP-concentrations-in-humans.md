## How to model concentrations of persistent organic pollutants in humans?

We recently published an article about estimating dioxin concentrations based on measured PCB concentrations ([Rantakokko et al., 2020](https://doi.org/10.1016/j.chemosphere.2020.127137)). 

## Answer (summary)

Based on the examination described below, we should use body burden rather than concentration as our variable of interest, as the model becomes simpler. This also means that the measured concentrations need to be converted to body burdens using body fat mass based on data about e.g. weight, height, BMI, leptin concentration, impedance, and other measurements available. This is a separate model that will be described later.

Because the intake varies during years and age in a non-linear and non-monotonous way, it might be easiest if we just develop an iterative model based on the differential equation by Ritter (see below), rather than trying to estimate an integral function for accumulation. This gives us

`B(t) = B(t-1) -k*B(t-1) + I(t-1,t0)`

and with the intake model

`B(i,t,y) = B(t-1) -k*B(t-1) +  U * A * W(i,t-1) * E(a,b,y-1) * P(t-1),`

and for 1980 and 2001, there are observations of C:

`C(i,t,y) = B(i,t,y) / M(i,t).`

The variables in the model:

* B = body burden of the POPs at individual level with indices i = individual, t = age, y = calendar year
* k = elimination constant elimination constant for each POP from the body. This can also be evaluated in the model, using Ritter et al estimates as priors. Or are there good published k estimates available?
* U = 365, constant for unit conversion (1/day --> 1/year)
* A = 0.9, absorption fraction of POPs from the gut. Typically close to 1, but more precise POP-specific data may be available.
* W = body weight of an individual. Comes from LASERI data.
* E = reference daily exposure at year y using parameters a and b. 
* a = exposure at year 2000
* b = 0.07 1/a, rate of decrease of the POP in the environment and intake
* P = age-dependent factor to adjust for breast feeding and other age-dependent POP exposure. Should we include individual variation of amount of breast feeding? Yes we should, if that makes a difference for conclusions.
* C = observed concentrations of the POPs at individual level (i) at different ages (t).
* M = body fat amount (in kg) of an individual. Comes from a separate model.

## Rationale

### How to model individual concentration trends?

[Ritter et al](https://doi.org/10.1289/ehp.1002211) published a study of modelled persistent organic pollutant (POP) concentrations from 1940 to 2020 by assuming an upward trend from 1940 to 1970, and a downward trend thereafter. They also modelled individual concentration trends, as the intake changes due to age (e.g. breastfeeding is a major source) and calendar time (due to changing emissions to the environment). They defined the model as differential equation for one representative individual:

`dC(t)/dt = -(k + 1/M(t)*dM(t)/dt)*C(t) + I(t,t0)/M(t),`

where C is POP concentration, t is age, k is elimination constant, M is the lipid mass of the individual, I is intake of the POP, and t0 is the calendar time of birth. Here, I use somewhat different names for the parameters to make equations easier to read. 

We can simplify the equation by looking at body burden B=C*M rather than concentration, because in this model neither the elimination k nor intake I depend on lipid mass. In the alternative version, we don't need to consider dilution of POP due to lipid mass changes.

`dB(t)/dt = -k*B(t) + I(t,t0)`

#### Intake estimation

POP intake is defined in the Ritter et al. model as

`I(t) = U * A * W(t) * E(y) * P(t),`

where I(t) is the individual POP intake at age t (ng/d), U is a constant for unit conversion, A is the absorbed fraction of the POP, W is body weight (kg), E(y) is a reference daily exposure (ng/kg/d) at year y, and P is a proportionality factor adapting E to younger ages according to [Alcock et al., 2000](https://doi.org/10.1016/S0269-7491(99)00298-5). (Or should we use the EFSA risk assessment modelling instead?)

Reference exposure E(y) should be described parametrically with a few parameters, e.g. 

`E(a,b,y) = a*exp(-b*(y-2000)),`

where a is exposure level at year 2000, y is calendar year, and b is the rate of decrease in the environment. A previous version assumed an initial increase, but preliminary examination suggested that our data is mostly post-peak and we don't need to worry about non-linear trends in the environment.

#### Iterative model with varying intake (primary choice)

See Answer above.


Only average breast feeding is included here in P. That will require an improved model, because there is data available for individual estimation.
* These variables will come from data: U, A, W, P, M (with some simple fat model).
* The distributions of these variables will be estimated from the model: k, a, P.
* The dependent observed variable is C.

#### Constant intake (secondary choice; this is not used in the current model)

If we assume constant intake (for a defined period), we can integrate:

`B(t) = I/k - c exp(-k t)`

 and then scale the equation for POP concentration:

`C(t) = (I/k - c exp(-k t))/M(t)`

where c is a constant that adjusts the initial conditions (e.g., if C(0)=0, then c=I/k). The equation consists of two parts: I/k is the body burden that will eventually be achieved if the situation stays constant, and c exp(-kt) tells how far we are from the steady state at time t.

### How to model lipid mass of an individual?

There must be a straightforward equation for this. The minimum data is probably weight and height (and therefore BMI), but further examination should be done to identify an optimal model if more data is available.

### Data about parameters

* R.E. Alcock, A.J. Sweetman, Ching-Yi Juan, K.C. Jones. A generic model of human lifetime exposure to persistent organic contaminants: development and application to PCB-101. Environmental Pollution Volume 110, Issue 2, November 2000, Pages 253-265. https://doi.org/10.1016/S0269-7491(99)00298-5
* Roland Ritter, Martin Scheringer, Matthew MacLeod, Claudia Moeckel, Kevin C. Jones, and Konrad Hungerbühler. Intrinsic Human Elimination Half-Lives of Polychlorinated Biphenyls Derived from the Temporal Evolution of Cross-Sectional Biomonitoring Data from the United Kingdom. Environ Health Persp Vol. 119, No. 2, 1 February 2011 https://doi.org/10.1289/ehp.1002211
