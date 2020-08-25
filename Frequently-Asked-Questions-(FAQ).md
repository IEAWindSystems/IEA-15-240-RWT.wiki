# Errata

## Fixed-bottom report (https://www.nrel.gov/docs/fy20osti/75698.pdf)
- Figure 3-3 is non-dimensional and should not have the '[m]' included
- Table 5-1 entry for Nacelle total minus hub Iyy has an extra 0 in the end and should be 12,244,781 kg*m^2

# Questions

- [Is fatigue accounted for?](#is-fatigue-accounted-for)
- [Have you considered uprating?](#have-you-considered-uprating)
- [Can the hub height be lowered?](#can-the-hub-height-be-lowered)
- [Can I use BeamDyn?](#can-i-use-beamdyn)

## Is fatigue accounted for?

No detailed fatigue load analysis was performed in the report.  We also do not have plans or the resources to add that at this time.  As a conservative baseline, we expect the fatigue performance to be fair, but certainly not optimized, whether looking at the blades, tower, monopile, or other components.

## Have you considered uprating?

We do not have plans to uprate the turbine at this time.  We understand that having a single rotor design for both fixed-bottom and floating applications means it is likely suboptimal for both.  Reference turbines are meant to be a starting point for improvement, redesign, and the addition of new technologies.  We know the specific power is on the low side and the bigger blades lead to a heavy nacelle and require a larger substructure.  We were trying to be a little forward looking with our choice of 240m and 15 MW, expecting specific power to decrease over time for offshore machines.  If uprated, the drivetrain, generator, and bed plate would all have to be redesigned, as they were designed specifically for torque outputs of the current rotor.  The tower would likely need to be modified too as the maximum thrust and RNA mass change, but this would be more simple.


## Can the hub height be lowered?

With a rotor radius of 120m, the hub height of 150m was chosen to have a very conservative blade tip to wave clearance.  We do not think there would be any major technical issues with reducing the hub height by 10m. This could have some positive effects for floating applications.  However, we would not reduce it beyond 140m, otherwise it will approach some worst case extreme wave heights.


## Can I use BeamDyn?

The OpenFAST model files are configured to use ElastoDyn by default.  To use BeamDyn, set `DT = 0.0005` and `CompElast = 2` in the FST-file.