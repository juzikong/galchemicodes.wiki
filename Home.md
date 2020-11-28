# Galaxy chemical evolution codes

## Overview

The galaxy chemical evolution models consider different amount/choices of physics and can be classified according to these. 

The main differentiations are:

**Mixing-zone/Hydrodynamical**

* _Mixing-zone model_ assume the gas is well/stochastically-mixed, useful for fast computational tests; 

* _Hydrodynamical simulation_ provides 3D resolution and constraints on the local SFR.

**Monolithic/Hierarchical**

* _Monolithic models_ simulate a single galaxy with a given environment;

* _Hierarchical models_ consider galaxy evolution in a cosmological context. This includes possible interaction, disruption, and merging events between galaxies.

**Note:** There is no pure numerical model. It is impossible to simulate baryonic physics in detail on large scales thus all model must apply some kinds of analytical simplification thus being a semi-analytical model. Following this point, the more "realistic" model considering more physic processes is not necessarily realistic if these processes are not constrained by independent observation but acting as a free parameter in the model. It is important to check whether the adopted model actually contains less number of free parameters than the observational relations to be fitted.

## Monolithic mixing-zone models

### Matteucci et al.
Private code

### Nomoto et al.
Private code

### NuPyCEE
For-public code

[Repository of NuPyCEE](https://github.com/NuGrid/NuPyCEE)

[Côté et al. (2017) The Impact of Modeling Assumptions in Galactic Chemical Evolution Models](https://iopscience.iop.org/article/10.3847/1538-4357/835/2/128)

### GalIMF
Open-source code

[Repository of GalIMF](https://github.com/Azeret/galIMF)

**Time structure:** The computational time of GalIMF is proportional to the square of the number of the timestep (the number of stellar populations with different ages) because the yield of a stellar population depends on its metallicity which depends on the yield of each previous stellar population (this is different from the binning simplification [L-GALAXIES](https://github.com/juzikong/galchemicodes/wiki/Home/_edit#l-galaxies-the-millennium-simulation) applied). Due to the possible significant variation of the galaxy-wide stellar initial mass function (gwIMF), GalIMF applies a timestep of 10 Myr. The total number of timestep depends on the star-formation timescale, can be 100 to 1000, making the code significantly **slower and more accurate** than other models.

## Hierarchical mixing-zone model

### L-GALAXIES (the Millennium simulation)

[Homepage](https://lgalaxiespublicrelease.github.io/)

**Time structure:** The computational time of L-GALAXIES is linearly related to the number of timesteps. The L-GALAXIES time structure is made up of 63 stellar populations with different ages (when run on the Millennium simulation) each considering 20 previous time bin, meaning the stellar age that determines the stellar-yield and the number of SNIa (the DTD) can only have 20 different values. This simplification is achieved by applying a dynamic time bin: each galaxy has SFH, metallicity and element abundance history arrays of only 20 time bins. As time elapses in the simulation, the width of older bins (those storing data from higher redshifts) increases, can be up to about 3 Gyr wide, while new bins are ‘activated’ with a default width of one timestep (e.g., total simulation time / 63). Thus, the whole history of each galaxy can be stored with a time resolution that decreases with lookback time, keeping a higher time precision at recent times. 

Reference: [Yates et al. (2013) Modelling element abundances in semi-analytic models of galaxy formation](https://ui.adsabs.harvard.edu/abs/2013MNRAS.435.3500Y/abstract)

The dynamic time structure is extremely valuable in reducing computational cost. However, **one cannot apply the current time structure for all galaxies**. For example, the star formation and chemical enrichment of the massive elliptical galaxy is more violent at an earlier time with most of its population formed in the first few Gyr of the Universe. It is known that the element yield (ratio) of massive stars depends sensitively on the stellar initial metallicity (e.g. [Yan et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...629A..93Y/abstract) their figure 4 lower panel). Therefore, the high-redshift starburst galaxies certainly require a higher time resolution at the high redshift. The time structure of the code can be improved by requiring a minimum number of metallicity bin (in addition to the 20 time bins) where stellar populations belong to different metallicity bins cannot be binned together, therefore, depending on the chemo-evolution history of each individual galaxies. Such an improvement may be intrinsically difficult for chemical evolution codes designed for cosmological simulations such as L-GALAXIES because it applies the same time structure for all galaxies which allows the preparation of a look-up table that greatly reduce the computational time for the parallel simulations of many millions of galaxies.


