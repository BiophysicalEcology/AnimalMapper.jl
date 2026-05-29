# Animal Mapper Planning

This package should integrate microclimate and heat exchange models with metabolic/life cycle models, thermal response models and behaviour/control models to mechanistically compute animal niches and map them to space and time.

Thus it will integrate the following packages:
- **MicroclimateMapper.jl**
- **HeatExchange.jl**
- **BiophysicalBehaviour.jl**
- **ThermalPhysiology.jl**
- **BiologicalScaling.jl**
- **DEBtool_J.jl**

It should be set up to run the Dynamic Energy Budget models, which are a first principles (thermodynamic closure) theory for organismal metabolism, as the preferred approach. These models cover the whole life-cycle dynamically as a function of food and temperature, with all mass fluxes in and out being specified thereby permitting full water balance to be calculated and the metabolic heat production needed for the heat budget model. Other "snapshot/static" models of a specific life stage should also be possible, e.g. computing "discretionary" energy and water using empirical functions, including those from BiologicalScaling.jl.

## Calculating thermal responses

This package should allow body temperature trajectories to be converted to thermal performance and thermal death time curves, via MicroclimateMapper.jl combined with ThermalPhysiology.jl.

## Elaboration of the DEBtool_J.jl code

The DEB simulation models in DEBtool_J.jl currently compute only the four main state variables, reserve E, structure V, maturity H and reproduction R. However there are other derived outputs and processes that can be included as part of the life cycle trajectory calculation.

The auxiliary theory permits the calculation of dry and wet mass, mass fluxes (food, O2 in, CO2, H2O, nitrogenous waste out), the powers for all the processes, and the heat and entropy production. 

A model of the stomach can be implemented so that the wet mass can include this stomach mass and feeding can be driven by stomach dynamics. 

Starvation responses (rules) can be included where structure is consumed as reserves run out, or reproduction buffer is used.

A model of the handling of the reproduction buffer can be included, where the reproduction buffer empties into a batch buffer and is then dispensed as clutches of a certain size.

Another important variant is reproductive parity, ranging from oviparity (egg laid at or before fertilisation), ovoviviparity (egg laid after some level of development) and viviparity (egg hatches in mother) and varying degrees of nutritive supply can occur. In the extreme case of a foetus, the embryo has unlimited resources from the mother and this type of embryonic growth is included in DEBtool_J.jl, but ovoviviparity is not. In AnimalMapper, we need the option for the egg to be inside the mother and therefore experincing the mother's body temperature rather than directly interactive with the environment.

An ageing model can be included.

Examples of how all of these things can be calculated can be found in c:/git/NicheMapR/R/DEB.R and c:/git/NicheMapR/R/ectotherm.R, c:/git/NicheMapR/src/ECTOTHERM.f esp. lines 3833-3925 and the DEB output at 4230-4329, and c:/git/NicheMapR/src/DEB.f with the reproductive phenology controlled by c:/git/NicheMapR/src/PHOTOPERIOD.f git/NicheMapR/src/BREED.f. The viviparous mode uses git/NicheMapR/src/DEB_BABY.f

## Static energy and water budgets

Functions can be included that characterise the energy and water budget statically in terms of growth and life stage based on emprical functions. The example function is in c:/git/NicheMapR/R/water_metabolism.R

## Integration with behaviour

The BiophysicalBehaviour.jl package includes algorithms for thermoregulatory responses, including changes in the parameters of the organism (posture, solar absorptivity, panting etc.) and changes in environment (e.g., shade seeking, moving below ground). These should be integrated here with MicroclimateMapper.

When the DEB model is operating (or some other life-cycle model), behaviour can respond to other states of the organism, including its dehydration state, hunger state, reproductive state. And feeding can be driven by whether the animal is able to be active at a given time. The reproductive state of an organism (is it allocating reproduction buffer to the batch buffer) can be linked to the environment via photoperiod. All these responses involve information about the environment and body leading to changes the metabolic state.

Ideally all control theory/behaviour goes in BiophysicalBehaviour.jl.

## Strategy for implementation and integration of models

The package code should be fully declarative via multiple dispatch, with a setup following the approach in c:/git/Microclimate to allow different modules to be swapped in and out and added to the relevant folders under src. I've already suggested some folders under src but I'm open to alternatives. An "AnimalProblem" should be set up and then a 'solve' function to solve the problem.

There should be capacity for parameter values of the various models to change between life stages, e.g. so an egg cannot thermoregulate, a pupa goes underground and remains there until eclosion, the thermal response of different stages can change, etc.

The simultions integrating DEB models with behaviour need to run on an hourly (or sub-hourly) time step, computing the heat budget via behaviour and then the DEB model. The heat budget informs the DEB model of the body temperature, and whether food is available. The DEB model gives the heat budget model the metabolic rate and size of the animal. The size has consequences for microclimate due to height above ground and for surface area and volume related exchanges.

One of the more important structural questions is to what extent DEBtool_J is added to and to what extent the additional DEB model functionality is put in this package.