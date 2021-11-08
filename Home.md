# Galaxy chemical evolution codes

Protocol:

_Word referring to a specifically defined meaning_

`Definition/Highlight`

**Name of a code or project/The title of a subsubsection**

[Citation/Internal link]()

> Comment/Summary/Sidenote

## Overview

The galaxy chemical evolution models consider different amount/choices of physics.

The following sections classify the models based on two major differences: _Mixing-zone_ v.s. _Hydrodynamical_ model and _Galactic_ v.s. _Cosmological_ simulation.

**Mixing-zone v.s. Hydrodynamical model**

* `Mixing-zone` model assumes the gas in each zone is well/stochastically-mixed. It can be coupled to cosmological N-body simulations.

* `Hydrodynamical` simulation provides 3D resolution and constraints on the local SFR. It self-consistently includes star formation, SNe feedback and metal enrichment from SNII and SNIa.

* The intermediate approaches combine the mixing-zone model with a prescription of effects such as galactic winds, merger-driven starbursts, and ram-pressure stripping. 

> The mixing-zone model has the advantage of a far smaller computational cost, allowing an easier exploration of the variation of free parameters in the model.

> The "semi-analytic model" or SAM is often referred to in publications. We note that analytical relations and look-up tables are involved, to a certain extent, in both mixing-zone and hydrodynamical models. The difference between mixing-zone and hydrodynamical models is whether the mass-particle/well-mixed zone (for star or gas) has an evolvable 3D coordinate.

> In reality, the ISM is not well mixed. Stochastic models (Argast et al. 2002; Ishimaru, Prantzos & Wanajo 2003; Cescutti 2008) can involve inhomogeneous mixing statistically. These more "realistic" model (and the intermediate approaches mentioned above), considering more physic processes, is not necessarily more realistic if the processes are not effectively constrained by independent observation but acting as a free parameter (see e.g. [Côté et al. 2016](https://ui.adsabs.harvard.edu/abs/2016ApJ...824...82C/abstract) & [2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...835..128C/abstract), [Andrews et al. 2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...835..224A/abstract)). It is therefore important to compare the number of free parameters with the number of observational constraints. Keep in mind that although not all the free parameters have a significant effect on the chemical evolution results, many seemingly independent measurements also degenerate (correlate) under a low resolution.

**Galactic simulation v.s. Cosmological simulation**

* `Galactic` models simulate a single galaxy within a given environment;

* `Cosmological` models consider galaxy evolution in a cosmological context. This includes possible interaction, disruption, and merging events between galaxies and SFH given by the merging history. Varies intermediate studies make galaxy cluster scale simulations adopting certain cosmology. All these models that simulate the interaction of more than one galaxies are considered as _cosmological_ models.

> The most simple and widely applied model is the Galactic mixing-zone model. Its interaction with the intergalactic medium (IGM) (inflow/outflow rule) is prior defined. There are also hydrodynamical-galactic models such as **FIRE** which can run with a chemical evolution code. On the other hand, cosmological models study cosmology with hydrodynamical code do not simulate every single galaxy hydrodynamically but use mixing-zone approximation.


Other important properties of a model include:

**Star formation history (SFH)**

The SFH of a galaxy in a _cosmological_ model assuming standard cosmology is often determined by the dark matter merger tree (merger history) along with a baryon--dark-matter density correlation and a SFR--baryon-density relation (i.e. the Kennicutt–Schmidt law).

On the other hand, _galactic_ simulations assume an empirical SFH. This is performed either by assuming the SFH directly or by assuming a baryonic infall history along with the Kennicutt–Schmidt law. Chemical evolution studies of a specific galaxy can apply the SFH determined by observation (e.g. SPS).


**Time structure**

Galaxy chemical `evolution is all about time`. Stars with different mass results in different chemical yields within a different lifetime which affects the following stellar populations because the star formation and the stellar evolution all depend on the metal abundance. Therefore, the time structure of a chemical evolution code is of crucial importance and a critical property of the code. How large is a timestep? What simplifications of the gas metal abundance for a given timestep (at a given location) is applied? These, along with other most basic information, need to be revealed. It is not only the theoretical formalism a code intends to simulate but also the actual implication of the formalism in the code that matters.

**Instantaneous Recycling Approximation (IRA)?**

Many models before about the year 2010 assume the IRA, i.e. they neglect the dependence of stellar lifetimes on stellar mass, and assume that gas recycling and chemical enrichment occur ‘instantaneously’. Modern model track the yield of SNII, SNIa, and AGB stars where the latter two cannot apply IRA.

**Adjustable metal yield?**

Some studies adjust the yields of metal elements or the rate of SNIa in their model in order to fit certain observational constraint.

> The better approach (e.g. in [Arrigoni et al. 2010](https://ui.adsabs.harvard.edu/abs/2010MNRAS.402..173A/abstract)) would be to show straightforwardly that the model with assumed assumptions cannot fit the observation then suggest modifications on this fiducial model because the possible option includes but is not restricted to an adjustment on the metal yields.

Different yield tables are compared by, e.g., [Philcox et al. (2018)](https://ui.adsabs.harvard.edu/abs/2018ApJ...861...40P/abstract).

**Environment-dependent IMF?**

Recent developments of the chemical evolution models have started to adopt non-canonical variable IMFs that depends on the local gas density, mentallicity and/or other properties. For example, 
[Recchi et al. 2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...499..711R/abstract),
[Haas & Anders 2010](https://ui.adsabs.harvard.edu/abs/2010A%26A...512A..79H/abstract)
[Ploeckinger et al. 2014](https://ui.adsabs.harvard.edu/abs/2014MNRAS.437.3980P/abstract)
[Recchi et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.4168R/abstract),
[Gargiulo et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.3820G/abstract),
[Fontanot et al. 2017](http://adsabs.harvard.edu/abs/2017MNRAS.464.3812F), 
[2018](https://ui.adsabs.harvard.edu/abs/2018MNRAS.479.5678F/abstract), 
[Yan et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...629A..93Y/abstract), 
[2020](https://ui.adsabs.harvard.edu/abs/2020arXiv200311029Y/abstract), 
[Lacchin et al. 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.495.3276L/abstract).

Most chemical evolution models were developed initially for invariant IMF assumption and then modified to adopt a variable IMF. It is not always the case that this paradigm shift is done or explained correctly.

> Many models assume the single degenerate SNIa scenario where the SNIa rate depends on the number and lifetime of the companion star thus depends on the IMF shape. Therefore, the IMF dependence is encoded in this original formulation and the model can adopt different IMFs effortlessly. However, the calculation using the original single degenerate formulation is complicated and costly. The models usually apply an analytical fit of the SNIa rate result for certain given IMF thus assuming, not in the SNIa formulation or theory but in the implementation of the SNIa formulation in the code, that the IMF is invariant (e.g. [Lia et al. (2002)](https://ui.adsabs.harvard.edu/abs/2002MNRAS.330..821L/abstract)). Another popular SNIa rate formulation is the power-law DTD formulation which does not depend on the IMF shape explicitly in the first place and requires recalibration on the total SNIa number for each new IMF shape as is done by [Yan et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...629A..93Y/abstract). We urge the researchers to check and explain in more detail on how their galaxy model assuming invariant IMF is transformed into the variable IMF paradigm if this information has not been covered in their previous publications.


## Galactic Mixing-zone models

### Matteucci et al.

Private code.

The time structure is not important for their initial model ([Matteucci & Greggio 1986](https://ui.adsabs.harvard.edu/abs/1986A%26A...154..279M/abstract)) which adopts a stellar formation and evolution (yield) prescription that is independent of the metallicity. The later version of their code adopts metal-dependent element yields ([Matteucci & Tornambe 1987](https://ui.adsabs.harvard.edu/abs/1987A%26A...185...51M/abstract)) but the time structure of this code has not been revealed.

> [Yan et al. 2020](https://ui.adsabs.harvard.edu/abs/2020arXiv200311029Y/abstract) compare the stellar yield with the galaxy chemical evolution result of the code by Matteucci et al. and argue that their time step might be too large (~100 Myr) to represent the first few generations (metal-poor) of stars.

Some studies from Matteucci et al. apply IRA (e.g. [Spitoni et al. 2010](https://ui.adsabs.harvard.edu/abs/2010A%26A...514A..73S/abstract) and [Recchi et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.4168R/abstract)) and/or a variable IMF. For example, 

[Calura et al. 2010](https://ui.adsabs.harvard.edu/abs/2010MNRAS.406.1985C/abstract), [Vincenzo et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.449.1327V/abstract), [Palla et al. 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.494.2355P/abstract), and [Lacchin et al. 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.495.3276L/abstract) explore the effects of the IGIMF theory.

[Recchi et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.4168R/abstract) IRA, IGIMF, 

[Recchi et al. 2009](https://ui.adsabs.harvard.edu/abs/2009A%26A...499..711R/abstract) provides an analytical solution (i.e. no previous time-step involved to calculate the result for a given time) for the average chemical yield of a stellar population with IGIMF.

> The analytical solution is achieved by neglecting the metallicity dependence on the IMF and stellar yield as well as by providing an SFH as a presumption. Noteworthy for this paper is that it emphasizes and demonstrate specifically, for the first time, that the SNIa rate depends on the shape of the IMF. The Single Degenerate Scenario of SNIa formation is able to account for the IMF variation automatically which is not the case, however, when a functional form DTD is assumed.

[Ballero et al. 2006](https://ui.adsabs.harvard.edu/abs/2006NewA...11..306B/abstract)

[Matteucci 1994](https://ui.adsabs.harvard.edu/abs/1994A&A...288...57M/abstract) discuss the possible effect of a galaxy-mass-dependent IMF.


### Vazdekis et al.

Private code.

[Vazdekis et al. (1996)](https://ui.adsabs.harvard.edu/abs/1996ApJS..106..307V/abstract) introduces galaxy chemical evolution to their galactic stellar population synthesis (SPS) study ([MILES](http://research.iac.es/proyecto/miles/)). This makes their multi-stellar-population-synthesis more realistic.

### Thomas et al.

Private code.

[Thomas et al. (1998)](https://ui.adsabs.harvard.edu/abs/1998MNRAS.296..119T/abstract).

[Thomas et al. (1999)](https://ui.adsabs.harvard.edu/abs/1999MNRAS.302..537T/abstract) discusses variable IMF.

### Erb

[Erb (2008)](https://ui.adsabs.harvard.edu/abs/2008ApJ...674..151E/abstract) A Model for Star Formation, Gas Flows, and Chemical Evolution in Galaxies at High Redshifts.

### Nomoto, Kobayashi et al.

Private code.

### Tsujimoto et al.

Private code.

[Tsujimoto et al. (2010)](https://ui.adsabs.harvard.edu/abs/2010PASJ...62..447T/abstract) and [Bekki & Tsujimoto (2012)](https://ui.adsabs.harvard.edu/abs/2012ApJ...761..180B/abstract) published a private model descended from Matteucci et al.

[Bekki (2013)](https://ui.adsabs.harvard.edu/abs/2013ApJ...779....9B/abstract) applies Tsujimoto's model to study the bottom-heavy IMF in elliptical galaxies.


### OMEGA

Open-source code.

OMEGA (One-zone Model for the Evolution of GAlaxies) is part of the [NuGrid Python chemical evolution environment (NuPyCEE)](http://nugrid.github.io/NuPyCEE/index.html) package and is publicly available online at [the Repository of NuPyCEE](https://github.com/NuGrid/NuPyCEE)

OMEGA ([Côté et al. 2016](https://ui.adsabs.harvard.edu/abs/2016ApJ...824...82C/abstract) & [2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...835..128C/abstract)) is a single-zone _galactic_ model with comprehensive physics processes including the mass evolution of galactic dark matter halo.


### Chempy

Open-source code.

**Chempy** ([Rybizki et al. 2017](https://ui.adsabs.harvard.edu/abs/2017A%26A...605A..59R/abstract)) is an [open-source code](https://github.com/oliverphilcox/ChempyMulti) designed to sample the posterior probability distribution in the full model parameter space and test data-model matches for different nucleosynthetic yield sets.

### flexCE

Open-source code.

**FlexCE** ([Andrews et al. 2017](https://ui.adsabs.harvard.edu/abs/2017ApJ...835..224A/abstract)) is an [open-source](https://github.com/bretthandrews/flexCE) one-zone chemical evolution code. 

The Andrews et al. 2017 model is evolved for 12 Gyr with time steps every 30 Myr, which corresponds to the lifetime of the longest-lived star that will explode as a CCSN.

### GalIMF

Open-source code. 

[GalIMF](https://github.com/Azeret/galIMF) ([Yan et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...629A..93Y/abstract)) is a single-zone _galactic_ model developed specifically to test the effect of the variable IMF. Therefore, the model applies the simple closed-box assumption (no galactic in-/out-flow), that is only appropriate for elliptical galaxies with a short star formation timescale (instead of disc galaxies like the MW), to minimus the free input parameters and focus on the discussion of IMF variation.

Different from the models that assume an invariant IMF that can apply a limited number of look-up table for the yield of previous stellar populations, the computational time of GalIMF, involving unlimited or at least a much larger number of possible situations due to the IMF variation, is proportional to the square of the number of the timestep (the number of stellar populations with different ages).

> **Time structure:** The yield of a stellar population depends on its metallicity which depends on the yield of each previous stellar population (this is different from the binning simplification [L-GALAXIES](https://github.com/juzikong/galchemicodes/wiki#l-galaxies) and [GAEA](https://github.com/juzikong/galchemicodes/wiki#galaxy-evolution-and-assembly-gaea) applied). Due to the possible significant variation of the galaxy-wide stellar initial mass function (gwIMF), GalIMF applies a timestep of 10 Myr. The total number of timestep depends on the star-formation timescale, can be 100 to 1000, making the code significantly **slower and more accurate** than other models, optimized for galaxies with a short starburst formation history.

> It is inefficient to apply the **GalIMF** code for a simulation assuming time-invariant IMF. On the other hand, **GalIMF** calculate time-variant IMF simulations more accurately.


### VICE

Versatile Integrator for Chemical Evolution (VICE, [Johnson & Weinberg 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.498.1364J/abstract)) focuses on versatility in specifying star formation histories, gas accretion histories, and star formation laws as arbitrary functions of time. Apply instantaneous explosion for the CCSN.

[VICE website](https://vice-astro.readthedocs.io/en/latest/index.html)



## Cosmological Mixing-zone models

### Nagashima et al.

Private code.

[Nagashima et al. (2005)](https://ui.adsabs.harvard.edu/abs/2005MNRAS.358.1247N/abstract) incorporate metal enrichment into a semi-analytic galaxy formation model. Their study discusses non-canonical-shaped time-invariant IMF.


### Somerville et al.

Private code.

Initially applies IRA and tracks only SNII in [Somerville et al. (2008)](https://ui.adsabs.harvard.edu/abs/2008MNRAS.391..481S/abstract)
while SNIa is tracked in [Arrigoni et al. (2010)](https://ui.adsabs.harvard.edu/abs/2010MNRAS.402..173A/abstract) following the DTD formalism of [Greggio (2005)](https://ui.adsabs.harvard.edu/abs/2005A%26A...441.1055G/abstract) which does not account for the change on SNIa specific rate due to IMF variation.


### Calura et al.

Private code.

[Calura & Menci (2009)](https://ui.adsabs.harvard.edu/abs/2009MNRAS.400.1347C/abstract) incorporate metal enrichment (following Matteucci et al.) into a semi-analytic galaxy formation model. Their study discusses a star-formation-dependent IMF.




### L-GALAXIES

Open-source code, well documented. [Homepage](https://lgalaxiespublicrelease.github.io/)

Coupled to the [Millennium](https://github.com/juzikong/galchemicodes/wiki#gadget) Simulation. Multi-zone for each galaxy, comprehensive physics processes 

The computational time of **L-GALAXIES** is linearly related to the number of timesteps.

> **Time structure:** The **L-GALAXIES** time structure is made up of, typically, about 60 timestep that forms a new stellar population, each timestep considering 20 previous time bin, meaning that the age of stars formed in previous timesteps (where this age determines their stellar-yield and the number of SNIa) can only have 20 different values. This simplification is achieved by applying a dynamic time bin: each galaxy has SFH, metallicity and element abundance history arrays of only 20 time bins. As time elapses in the simulation, the width of older bins (those storing data from higher redshifts) increases, can be up to about 3 Gyr wide, while new bins are ‘activated’ with a default width of one timestep (e.g., total simulation time / 60). Thus, the whole history of each galaxy can be stored with a time resolution that decreases with lookback time, keeping a higher time precision at recent times. 
Reference: ([Yates et al. 2013](https://ui.adsabs.harvard.edu/abs/2013MNRAS.435.3500Y/abstract); [Henriques et al. 2020](https://ui.adsabs.harvard.edu/abs/2020MNRAS.491.5795H/abstract))

> **Time structure:** The rebinning of the past SFH of each galaxy in a number of steps smaller than the actual number of time-steps used in the galaxy formation model is extremely valuable in reducing computational cost and is applied in all the cosmological mixing-zone models. However, **one shall not apply this time structure for all galaxies**. For example, the star formation and chemical enrichment of the massive elliptical galaxy is more violent at an earlier time with most of its population formed in the first few Gyr of the Universe. It is known that the element yield (ratio) of massive stars depends sensitively on the stellar initial metallicity (e.g. [Yan et al. 2019](https://ui.adsabs.harvard.edu/abs/2019A%26A...629A..93Y/abstract) their figure 4 lower panel). Therefore, the high-redshift starburst galaxies certainly require a higher time resolution at the high redshift. This is an important point, especially when considering that the stellar IMF is a function of the metallicity and SFR. The time structure of the code can be improved by requiring a minimum number of metallicity bin and IMF shape bin (in addition to the 20 time bins) where stellar populations belong to different metallicity/IMF bins cannot be binned together, therefore, depending on the SFH and chemo-evolution history of each individual galaxies. Such an improvement may be intrinsically difficult (expensive) for chemical evolution codes designed for cosmological simulations because they apply the same time structure for all galaxies which allows the preparation of a look-up table that greatly reduce the computational time for the parallel simulations of many millions of galaxies.

### GAEA

Private code.

[GAEA](http://adlibitum.oats.inaf.it/delucia/GAEA/) (GAlaxy Evolution and Assembly) features:

* coupled to the [Millennium](https://github.com/juzikong/galchemicodes/wiki#gadget) simulation;

* the stellar feedback scheme based on results from **FIRE** hydrodynamical simulations. (Hirschmann et al. 2016);

* treatment for angular momentum exchanges between galactic components, and prescriptions for the cold gas, molecular (star-forming), and atomic components (Xie et al. 2017);

* variations of the stellar IMF is discussed in [Fontanot et al. (2017)](http://adsabs.harvard.edu/abs/2017MNRAS.464.3812F) without updating the analytical formulation for the SnIa rate of the previous model ([De Lucia et al. 2014](https://ui.adsabs.harvard.edu/abs/2014MNRAS.445..970D/abstract) their eq. 5) that is only correct for canonical invariant IMF.

> **Time structure:** As a solution of binning the past SFH, **GAEA** projecting metal restitution rates into the future, assuming that the ejected metals are distributed uniformly in the corresponding time bins in the future. Each SSP is attached with an array recording about 30 time-bins extend to 14 Gyr in the future, each contains the same number of SN events. Reference: ([De Lucia et al. 2014](https://ui.adsabs.harvard.edu/abs/2014MNRAS.445..970D/abstract))

> Very efficient time structure for the _cosmological_ chemical evolution simulation. But not necessarily efficient for the simulation of a single galaxy with a short star formation timescale since the projected metal restitution for the far future would not be useful. In such cases, integrate (binned) past stellar population (e.g. [GalIMF](https://github.com/juzikong/galchemicodes/wiki#galimf) and [L-GALAXIES](https://github.com/juzikong/galchemicodes/wiki#l-galaxies)) could be more efficient. Thus, one should choose the time structure (code) depending on the situation.


### SHARK

Open-source code. 

SHARK applies IRA for the chemical evolution ([Lagos et al. 2018](https://ui.adsabs.harvard.edu/abs/2018MNRAS.481.3573L/abstract)).

### Others

[Cora (2006)](https://ui.adsabs.harvard.edu/abs/2006MNRAS.368.1540C/abstract) implements a SAM of galaxy formation to [GADGET-2](https://github.com/juzikong/galchemicodes/wiki#gadget) accounting for metallicity dependent gas cooling. The variations of yields with stellar metallicities are neglected.


[Tescari et al. 2014](https://ui.adsabs.harvard.edu/abs/2014MNRAS.438.3490T/abstract): ANGUS (AustraliaN **GADGET**-3 early Universe Simulations)

[Gargiulo et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.3820G/abstract) modify the Cora (2006) model considering variable IMF. 

> [Gargiulo et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.3820G/abstract) implements the SNIa rate formalism presented by [Lia et al. (2002)](https://ui.adsabs.harvard.edu/abs/2002MNRAS.330..821L/abstract) which simplifies the calculation by providing an analytical fit to the numerical SNIa rate for a given invariant IMF. However, it is not mentioned in [Gargiulo et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446.3820G/abstract) whether they applied the same simplification. If yes, how they calculate the analytical fit for all (a selected collection of) possible IMF shapes in order to implement the variable IMF. If no, how they manage to implement their galaxy model in cosmological simulations with a reasonable computational time.


[Okamoto et al. 2017](https://ui.adsabs.harvard.edu/abs/2017MNRAS.464.4866O/abstract): applies [GADGET-3](https://github.com/juzikong/galchemicodes/wiki#gadget) to study the abundance scaling relation of galaxies.

> The mass of **GADGET** gas-particles can change by star formation and feedback but artificially avoid being too small.

[Vincenzo et al. 2018](https://ui.adsabs.harvard.edu/abs/2018MNRAS.480L..38V/abstract)

[Barber et al. (2018,2019)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.479.5448B/abstract) implement a chemical evolution model with an environment-dependent IMF on [**EAGLE**](https://github.com/juzikong/galchemicodes/wiki#gadget-treepmsph).


## Hydrodynamical code and simulations

### Overview

`Algorithm`

* **TREE**

TREE is a hierarchical O(N log N) force-calculation algorithm ([Barnes & Hut 1986](https://ui.adsabs.harvard.edu/abs/1986Natur.324..446B/abstract)).

* **PM**

[Particle-Mesh (PM)](https://en.wikipedia.org/wiki/Particle_Mesh) is a computational method for determining the forces in a system of particles by converting a system of particles into a grid of densities. Here, PM implies that the mesh is fixed.

* **AMR**

[Adaptive mesh refinement (AMR)](https://en.wikipedia.org/wiki/Adaptive_mesh_refinement) is an algorithm for solving the N-body problem, specifically for cosmological simulations. It uses a cubic grid meshed structure, with adaptive mesh refinement and multilevel relaxation where a cube in space with more than a predefined density of matter is recursively divided into a mesh of smaller cubes, suitable for parallel computing.

* **TreePM**

TreePM method ([Bagla 2002](https://ui.adsabs.harvard.edu/abs/2002JApA...23..185B/abstract)) is a combination of TREE code and PM code. It combines the automatic inclusion of periodic boundary conditions of PM simulations with the high resolution of tree codes. This is done by splitting the gravitational force into a short-range and a long-range component.

* **SPH**

[Smoothed-particle hydrodynamics (SPH)](https://en.wikipedia.org/wiki/Smoothed-particle_hydrodynamics) is a meshfree Lagrangian method for simulating the mechanics of continuum media. In SPH the resolution is put where the matter is.

* **TreeSPH**

TreeSPH ([Hernquist & Katz 1989](https://ui.adsabs.harvard.edu/abs/1989ApJS...70..419H/abstract)) is a Unification of SPH with the Hierarchical Tree Method.

`Code`

Cosmological simulation codes are developed using different approaches (_algorithms_). Some of the well-known _codes_ are introduced below with their main _algorithms_ attached in parentheses.

`Suite`

For example, [these projects](http://www.virgo.dur.ac.uk/Page_Projects/Projects/index.html) do cosmological (magneto-)(chemo-)hydrodynamical simulations with different _codes_. The figure below is a summary given by the [IllustrisTNG](https://www.tng-project.org/about/) project.

![Summary of hydrodynamical simulations](https://www.tng-project.org/static/tng/images/figure_sim_comparison_illustristng.png)


**_Chemical implementation_:**

The chemical evolution is calculated together with the dynamical evolution of the baryonic components (gas and stars), involving metal-dependent gas cooling rates.

The chemical evolution can be decoupled from the dynamical evolution of the dark matter halo and cosmology as post-processing (_implementation_) of a _suite_ with a different set of timesteps since the halo merger tree is independent of the chemical evolution. Different _implementation_ on the same _suite_ can give different results depending on the assumed baryonic-law.


### MACER

[Gan et al. (2019)](https://ui.adsabs.harvard.edu/abs/2019ApJ...875..109G/abstract) add a suite of chemical abundances to the MACER code for the **2-D** hydrodynamical evolution of massive elliptical galaxies.


### ART (AMR)

ART (adaptive refinement tree, [Kravtsov et al. 1997](https://ui.adsabs.harvard.edu/abs/1997ApJS..111...73K/abstract)) is a version of AMR.

The [**Bolshoi**](http://hipacc.ucsc.edu/Bolshoi/index.html) simulation _suite_ ([Klypin et al. 2011](https://ui.adsabs.harvard.edu/abs/2011ApJ...740..102K/abstract)), employing **ART**, follows the evolving distribution of a statistical ensemble of 8.6 billion particles of dark matter, each of which represents about 200 million solar masses, in a cube of 3-dimensional space about 1 billion light-years on edge.


### ENZO (AMR)

[Enzo](https://enzo-project.org/) ([Bryan et al. 2014](https://ui.adsabs.harvard.edu/abs/2014ApJS..211...19B/abstract)) is an open-source community-developed adaptive mesh refinement simulation code, designed for rich, multi-physics hydrodynamic astrophysical calculations, including magnetohydrodynamics (MHD) capabilities.


### RAMSES (TreeAMR)

[RAMSES](https://www.ics.uzh.ch/~teyssier/ramses/RAMSES.html) is a Fortran code developed to study large scale structure and galaxy formation. See [Teyssier (2002)](https://ui.adsabs.harvard.edu/abs/2002A%26A...385..337T/abstract).

Phantom of Ramses ([Lüghausen et al. 2015](https://ui.adsabs.harvard.edu/abs/2015CaJPh..93..232L/abstract)) assuming Milgromian dynamics is developed based on [RAMSES 1.0](http://irfu.cea.fr/Phocea/Vie_des_labos/Ast/ast_sstechnique.php?id_ast=904).

The [**Horizon-AGN**](https://www.horizon-simulation.org/) simulation _suite_ is a cosmological hydrodynamical simulation of 100 Mpc/h comoving volume with 10243 dark matter particles with the Planck cosmology, performed with RAMSES.

The [NewHorizon](https://new.horizon-simulation.org/) simulation _suite_ ([Dubois et al. 2020](https://ui.adsabs.harvard.edu/abs/2020arXiv200910578D/abstract)).

### FLASH (TreeAMR)

[FLASH](http://flash.uchicago.edu/) is an open (upon request) radiation MHD simulation code for plasma physics and astrophysics with a wide range of applications such as simulating a supernova explosion.

[Ploeckinger et al. 2014](https://ui.adsabs.harvard.edu/abs/2014MNRAS.437.3980P/abstract) studies the effect of variable IMF (upper-mass limit) on the chemo-dynamical evolution of tidal dwarf galaxies with **FLASH**.



### TREESPH (TreeSPH)

**TREESPH** ([Hernquist & Katz 1989](https://ui.adsabs.harvard.edu/abs/1989ApJS...70..419H/abstract)) is a Unification of SPH with the Hierarchical Tree Method.

[Lia et al. (2002)](https://ui.adsabs.harvard.edu/abs/2002MNRAS.330..821L/abstract) presents a hydrodynamical chemical evolution code which can be applied for a single galaxy or to the Tree–SPH cosmological simulations of galaxy clusters. 

> A downside of Lia et al. (2002) is that it reduces the computational load by applying a probabilistic approach where the gas and star particles in the simulation can turn to each other according to a certain probability but cannot change their mass. That is, an SSP always has its IMF weighted chemical yield while massive stars and low-mass stars yield at the same time even though the stars with different mass have exceedingly different lifetime and metal yield. Other hydrodynamical models, such as **GADGET**, can change the mass of particles.


### ChaNGa (TreeSPH)

[**ChaNGa**](https://github.com/N-BodyShop/changa/wiki/ChaNGa) (Charm N-body GrAvity solver, [Menon et al. 2015](https://ui.adsabs.harvard.edu/abs/2015ComAC...2....1M/abstract)) is an adaptable N-body and gas dynamics code.

The [**Romulus25**](https://mtremmel.github.io/research/romulus.html) cosmological simulation _suite_ using **ChaNGa** provides a sample of 1000s of galaxies ranging from dwarf galaxies to massive galaxies at the centres of small groups.

### GASOLINE (TreePM/SPH)

[GASOLINE](https://gasoline-code.com/) uses an identical SPH method as the **ChaNGa** code to solve the equations of gravity and hydrodynamics in astrophysical problems.

The **NIHAO** project (Numerical Investigation of a Hundred Astrophysical Objects) is a set of 100 cosmological zoom-in hydrodynamical simulation _suites_ performed using the GASOLINE code.

The **Eris** simulation _suite_ follows the assembly of a galaxy halo of mass M_vir = 7.9 × 10^11 M☉ with a total of N = 18.6 million particles (gas + dark matter + stars) within the final virial radius and a force resolution of 120 pc, running GASOLINE.


### GADGET (TreePM/SPH)

**GADGET** (GAlaxies with Dark matter and Gas intEracT) is an open-source parallel cosmological N-body/SPH simulation code. 

Main reference for [GADGET-2](https://wwwmpa.mpa-garching.mpg.de/gadget/): [Springel et al., (2005)](https://ui.adsabs.harvard.edu/abs/2005MNRAS.364.1105S/abstract).

Main reference for [GADGET-4](https://wwwmpa.mpa-garching.mpg.de/gadget4/): [Springel et al., (2020)](https://ui.adsabs.harvard.edu/abs/2020arXiv201003567S/abstract).

The code's origin as a tool for studying galaxy collisions, meant for simulations of cosmic structure formation and calculations relevant for galaxy evolution and galactic dynamics. It can be used for studies of isolated systems, or for simulations that include the cosmological expansion of space, both with or without periodic boundary conditions. In all these types of simulations, **GADGET** follows the evolution of a self-gravitating collisionless N-body system and allows gas dynamics (hydrodynamics) to be optionally included. The code is adaptive both in space and in time, and its Lagrangian character makes it particularly suitable for simulations of cosmic structure formation. Several post-processing options such as group and substructure finding, or power spectrum estimation are built-in and can be carried out on the fly or applied to existing snapshots. Through a built-in cosmological initial conditions generator, it is also particularly easy to carry out cosmological simulations. In addition, merger trees can be determined directly by the code.

The [**Millennium**](https://wwwmpa.mpa-garching.mpg.de/millennium/) ([Lemson & Virgo 2006](https://ui.adsabs.harvard.edu/abs/2006astro.ph..8019L/abstract)) and [**Millennium II**](https://wwwmpa.mpa-garching.mpg.de/galform/millennium-II/) ([Boylan-Kolchin et al. 2009](https://ui.adsabs.harvard.edu/abs/2009MNRAS.398.1150B/abstract)) simulation _suites_ use a specially adapted version of the publicly available code **GADGET**.

the [OWLS](http://www.virgo.dur.ac.uk/2010/02/12/OWLS/) (OverWhelmingly Large Simulations) project ([Schaye et al. (2010)](https://ui.adsabs.harvard.edu/abs/2010MNRAS.402.1536S/abstract)) tests the dynamical effects of a variable IMF that becomes top-heavy at high pressures. [Wiersma et al. (2009)](https://ui.adsabs.harvard.edu/abs/2009MNRAS.399..574W/abstract) implement a chemo-dynamics on **OWLS** but the chemical enrichment implementation considers the invariant Chabrier IMF.

[GAEA](https://github.com/juzikong/galchemicodes/wiki#galaxy-evolution-and-assembly-gaea) apply galaxy simulation on top of the **Millennium** simulation.

**LasDamas** is a project to simulate dark matter and its effect on the distribution of matter in the universe using **GADGET**-2. 

The [**EAGLE**](http://icc.dur.ac.uk/Eagle/) (Evolution and Assembly of GaLaxies and their Environments) simulation _suite_ ([Schaye et al. 2015](https://ui.adsabs.harvard.edu/abs/2015MNRAS.446..521S/abstract)), one of the largest cosmological hydrodynamical simulations ever, using nearly 7 billion particles to model the physics, was performed with a heavily modified version of the public **GADGET**-2 simulation code.


The **APOSTLE** project (A Project Of Simulating The Local Environment) is a _suite_ of hydrodynamical resimulations at various numerical resolution levels that use the subgrid physics developed for the **EAGLE** project (i.e. **GADGET**-3). These simulations reproduce, by construction, the main kinematics of the MW-M31 pair, and produce satellite populations whose overall number, luminosities, and kinematics are in good agreement with observations of the MW and M31 companions. The APOSTLE candidate systems thus provide an excellent testbed to confront directly many of the predictions of the ΛCDM cosmology with observations of our local Universe.

The [**Caterpillar**](https://www.caterpillarproject.org/) Project ([Griffen et al. 2016](https://ui.adsabs.harvard.edu/abs/2016ApJ...818...10G/abstract)), using P-**GADGET**-3 and **GADGET**-4, is a large _suite_ of dark matter only cosmological simulations of 35 Milky Way-sized galaxies. At a resolution of ∼10^4 M⊙ per particle and 50 Myr temporal resolution. 


### GIZMO (any mesh/SPH)

[GIZMO](http://www.tapir.caltech.edu/~phopkins/Site/GIZMO.html) is a publicly-available code descended from [GADGET](https://github.com/juzikong/galchemicodes/wiki#gadget).

The gravity solver of **GIZMO** is a heavily modified version of the **GADGET**-3 including improvements in the artificial viscosity, entropy diffusion, adaptive time-stepping, smoothing kernel, and gravitational softening algorithm.

The [FIRE](https://fire.northwestern.edu/) (Feedback In Realistic Environments) cosmological simulation _suites_ of galaxy formation directly resolve the interstellar medium of individual galaxies while capturing their cosmological environment, implementing sub-resolution processes with explicit small-scale models, thus reducing the reliance on adjustable model parameters. **FIRE** addresses the regulation of galaxy growth by “feedback”, the properties of galactic inflows and outflows, the morphological transformation of galaxies, the quenching of star formation in massive galaxies and the need for active galactic nucleus feedback, the escape fraction of ionizing photons from galaxies, and the effects of stellar feedback on dark matter halos. Chemical evolution under **FIRE** is described in [Escala et al. (2018)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.474.2194E/abstract)

[Simba](http://simba.roe.ac.uk/) is a _suite_ of galaxy formation simulations using **GIZMO** for exploring the co-evolution of galaxies, black holes, and circum- and inter-galactic gas within a cosmological context.

### AREPO (Tree-moving mesh/PM/SPH)

**AREPO** is a multi-purpose gravitation and finite-volume magnetohydrodynamics (MHD) code descended from [GADGET](https://github.com/juzikong/galchemicodes/wiki#gadget).

[Homepage](https://arepo-code.org/) and its [HITS page](https://www.h-its.org/2014/10/28/arepo/).

**AREPO** is a massively parallel gravity and magnetohydrodynamics code designed for problems of large dynamic range. It employs a finite-volume approach to discretize the equations of hydrodynamics on a moving Voronoi mesh and a tree-particle-mesh method for gravitational interactions. **AREPO** is originally optimized for cosmological simulations of structure formation but has also been used in many other applications in astrophysics.

The [**Illustris**](https://www.illustris-project.org/) and its successor [**IllustrisTNG**](https://www.tng-project.org/) is a large cosmological simulation of galaxy formation calculating the coupled dynamics of DM and gas (a _suite_) with the **AREPO** code [(Vogelsberger et al. 2014)](). On top of the numerical **AREPO** framework, the IllustrisTNG galaxy formation model includes the key physical processes needed to study the formation and evolution of galaxies, using individual particle time-stepping:

* Microphysical gas radiative mechanisms, including primordial and metal-line cooling and heating with an evolving background radiation field.
* Star formation in the dense interstellar medium.
* Stellar population evolution and chemical enrichment following supernovae Ia, II, and AGB stars, individually tracking elements: H, He, C, N, O, Ne, Mg, Si, and Fe (see [Naiman et al. 2017](https://ui.adsabs.harvard.edu/abs/2018MNRAS.477.1206N/abstract)).
* Stellar feedback-driven galactic-scale outflows.
* The formation, merging, and accretion of nearby gas by supermassive black holes.
* Multi-mode blackhole feedback operating in a thermal 'quasar' mode at high accretion states, and a kinetic 'wind' mode at low accretion states.
* The amplification of cosmic magnetic fields from a minute primordial seed field at early times.

The [**Auriga**](https://wwwmpa.mpa-garching.mpg.de/auriga/) _suite_ simulates Milky-Way like galaxies in a cosmological context at very high resolution, modelling gravity and ideal magnetohydrodynamics as well as a comprehensive model for galaxy formation physics. The main features of our galaxy formation model are as follows:

Primordial metal-line cooling with self-shielding corrections.
* Gas cells with a density greater than 0.13 particles per cubic cm enter the star-forming regime, in which the interstellar medium (ISM) is modelled as a two-phase medium composed of cold, dense clouds embedded inside a hot, ambient medium. The ISM is governed by an effective equation of state.
* Star formation occurs stochastically according to a KS-law and a Chabrier initial mass function.
* Stellar evolution, gas recycling and chemical evolution is followed through the distribution of mass and metals to surrounding gas cells at rates corresponding to Sn Ia, SN II and AGB stars. Nine elements (H, He, C, N, O, Ne, Mg, Si and Fe) are followed.
* Stellar feedback is implemented in the form of isotropic winds, which are launched stochastically from SNII sites at a velocity that scales with the local dark matter velocity dispersion. The mass and metal content of the winds is parametrised by the mass and metal loading factors, respectively. The winds are decoupled hydrodynamically until the wind particle enters a gas cell of density lower than a pre-determined threshold density, at which moment the energy (kinetic and thermal), metals, mass and momentum of the wind particle is deposited into the gas cell.
* Black holes are seeded at a mass of 10^5 solar masses in haloes of masses greater than 5x10^10 solar masses. Black holes are grown through merging and accretion from nearby gas cells. The accretion rate includes two channels: quasar mode and radio mode. The former is governed by Bondi-Hoyle-Lyttleton accretion and the latter balances energy losses from the X-ray halo. Both channels of feedback are thermal.
* Magnetic fields are seeded homogeneously at the beginning of the simulations (z=127) at a strength of 10^-14 Gauss. A divergence scheme is implemented to ensure ∇⋅B ≈ 0.


[Gutcke & Springel (2019)](https://ui.adsabs.harvard.edu/abs/2019MNRAS.482..118G/abstract) apply the local metallicity-dependent IMF to numerical simulations of 6 MW-analogues drawn from the **Auriga** zoom-in simulation project, assuming that the SNIa rate is independent of the IMF.

