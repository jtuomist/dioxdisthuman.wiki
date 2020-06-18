## How to model concentrations of persistent organic pollutants in humans?

We recently published an article about estimating dioxin concentrations based on measured PCB concentrations ([Rantakokko et al., 2020](https://doi.org/10.1016/j.chemosphere.2020.127137)). 

### How to model individual concentration trends?

[Ritter et al](https://doi.org/10.1289/ehp.1002211) published a study of modelled persistent organic pollutant (POP) concentrations from 1940 to 2020 by assuming an upward trend from 1940 to 1970, and a downward trend thereafter. They also modelled individual concentration trends, as the intake changes due to age (e.g. breastfeeding is a major source) and calendar time (due to changing emissions to the environment). They defined the model as differential equation for one representative individual:

`dC(t)/dt = -(k + 1/M(t)*dM(t)/dt)*C(t) + I(t,t0)/M(t),`

where C is POP concentration, t is age, k is elimination constant, M is the lipid mass of the individual, I is intake of the POP, and t0 is the calendar time of birth. Here, I use somewhat different names for the parameters to make equations easier to read. 

We can simplify the equation by looking at body burden B=C*M rather than concentration, because in this model neither the elimination k nor intake I depend on lipid mass. In the alternative version, we don't need to consider dilution of POP due to lipid mass changes.

`dB(t)/dt = -k*B(t) + I(t,t0)`

If we assume constant intake (for a defined period), we can integrate:

`B(t) = I/k - c exp(-k t)`

 and then scale the equation for POP concentration:

`C(t) = (I/k - c exp(-k t))/M(t)`

where c is a constant that adjusts the initial conditions (e.g., if C(0)=0, then c=I/k). The equation consists of two parts: I/k is the body burden that will eventually be achieved if the situation stays constant, and c exp(-kt) tells how far we are from the steady state at time t.

POP intake is defined in the Ritter et al. model as

`I(t) = U * A * W(t) * E(y) * P(t),`

where I(t) is the individual POP intake at age t (ng/d), U is a constant for unit conversion, A is the absorbed fraction of the POP, W is body weight (kg), E(y) is a reference daily exposure (ng/kg/d) at year y, and P is a proportionality factor adapting E to younger ages according to [Alcock et al., 2000](https://doi.org/10.1016/S0269-7491(99)00298-5). (Or should we use the EFSA risk assessment modelling instead?)

Based on this examination, we should use body burden rather than concentration as our variable of interest, as the model becomes simpler. This also means that the measured concentrations need to be converted to body burdens based on data about weight, height, BMI, leptin concentration, impedance, and other measurements available. This is a separate model that will be described later.

In summary, we need the following data in the toxicokinetic model.
* C(t): concentrations of the POPs at individual level, possibly at different time points.
* M(t): lipid mass of an individual. Comes from a separate model.
* B(t): body burden of the POPs at individual level. This is calculated as C(t)*M(t).
* k: elimination constant for each POP. This can also be evaluated in the model, using Ritter et al estimates as priors. Or are there good published k estimates available?
* W(t): body weight of an individual. Comes from LASERI data. (Do we need average assumptions?)
* A: absorption fraction for each POP. Typically close to 1, but more precise data is probably available.
* E(y): reference daily exposure at year y. This should be described parametrically with a few parameters, e.g. ax exp(-bx), where b is the decreasing parameter, a is adjusted to achieve relevant values, and x is years from a timepoint that resembles the start of the production of that POP. This curve shape does probably not reflect the increasing part very well, but that is less important for modelling recent or current concentrations.
* P(t): age-specific factor adjusting reference exposure. Should we include breast feeding here? And should we include individual variation of amount of breast feeding? Yes we should, if that makes a difference for conclusions.

### How to model lipid mass of an individual?

There must be a straightforward equation for this. The minimum data is probably weight and height (and therefore BMI), but further examination should be done to identify an optimal model if more data is available.

