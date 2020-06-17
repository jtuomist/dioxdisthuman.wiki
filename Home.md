## How to model concentrations of persistent organic pollutants in humans?

We recently published an article about estimating dioxin concentrations based on measured PCB concentrations ([Rantakokko et al., 2020](https://doi.org/10.1016/j.chemosphere.2020.127137)). 

### How to model individual concentration trends?

[Ritter et al](https://doi.org/10.1289/ehp.1002211) published a study of modelled persistent organic pollutant (POP) concentrations from 1940 to 2020 by assuming an upward trend from 1940 to 1970, and a downward trend thereafter. They also modelled individual concentration trends, as the intake changes due to age (e.g. breastfeeding is a major source) and calendar time (due to changing emissions to the environment). They defined the model as differential equation for one representative individual:

`dC(t)/dt = -(k + 1/M(t)*dM(t)/dt)*C(t) + I(t,t0)/M(t),`

where C is POP concentration, t is age, k is elimination constant, M is the lipid mass of the individual, I is intake of the POP, and t0 is the time of birth. We can calculate C by assuming constant I and integrating body burden B, the elimination of which does not depend on lipid mass:

`dB(t)/dt = -k*B(t) + I`

`B(t) = I/k + c exp(-k t)`

`C(t) = (I/k + c exp(-k t))/M(t)`

where c is a constant that adjusts the initial conditions (e.g., if C(0)=0, then c=-I/k). In other words, I/k is the body burden that would eventually be achieved if the situation stays constant.
