# Documentation

**Table of Contents**
* [What is AntennaCAT?](#what-is-antennacat)
* [Official Releases](#official-releases)
* [Electromagnetic Simulation Software Compatibility]()
  * [Licenses]()
* [Quick Start Guide](#quick-start-guide)
* [Downloading and Running AntennaCAT](#downloading-and-running-antennacat)
* [Settings](#settings)
* [Using AntennaCAT](#using-antennacat)
* [Design]()
  * [Using the Calculator]()
  * [Using a Replication Study]()
  * [Importing an Existing Script]()
  * [Loading an Existing Project Path]()
* [Using AntennaCAT]()
* [Design and Replication Studies]()
* [Optimizers]()





# What is AntennaCAT?
---


# Official Releases
--- 
## Past Releases

AntennaCAT has appeared in several publications during its development, however it was not publicly available until V2024.0.
Some features have been replaced, or removed, during the development process. The first table below summarizes the development of AntennaCAT as it was published in early literature. Table 2 summarizes the major updates (including the staggered release) as the code has become public.


Table 1: A Summary of AntennaCAT Features from Early Publication + Collaborative Repos
| Year | Publication Reference |     Major Features        | 
|------|-----------------------|---------------------------|
|  2022     |        | Early work. Ansys HFSS scripting for automating the parameter sweep of rectangular patch antennas in a Python UI. The template fill -> script generate -> Ansys HFSS simulation -> report export -> data process -> template fill.... loop works for ONLY the patch antenna. All simulation plot options are integrated for S parameters. | 
|  Aug. 2022|  ["Have a SDR? - Design and make your own antennas"](https://github.com/Dollarhyde/AntennaCalculator/blob/main/Have%20a%20Software%20Defined%20Radio%20-%20Design%20and%20make%20your%20own%20antennas.pdf)  |  [Dollarhyde's AntennaCalculator](https://github.com/Dollarhyde/AntennaCalculator) presented at DEF CON 30 RF Village  |
|  Jan. 2023    |  ["Automated Antenna Calculation, Design and Tuning Tool for HFSS"](https://ieeexplore.ieee.org/abstract/document/10043119) |  First public mention of AntennaCAT in literature: <ul><li>Ansys HFSS only automation, DIY integration</li><li>GUI interface</li><li>Integrated Antenna Calculator. Expands AntennaCAT from just Rectangular Patch parameter sweep</li><li>Batch data collection, report generation</li><li>Loading in existing scripts, automated parameter detection</li><li>Early ML attempts: SVM, Rule-Engine on the 3 topologies </li></ul>|
|  Jan. 2023    |  ["Generalized Machine-Learning Particle Swarm Optimization Antennas for CBRS"](https://www.usnc-ursi-archive.org/nrsm/2023/papers/1065.pdf) |  Demonstrated a binary grid-based genetic algorithm using an early version of an AntennaCAT branch called "GeneticCAT". This branch is not integrated into recent updates, but will likely be re-integrated after core features are released|
|  June. 2023   |  ["Patch Antenna Calculations and Fabrication Made Simple for Cyber Security Research"](https://peer.asee.org/43974)      |  first educational conference publication of the Antenna Calculator |
|  July 2023    | ["AntennaCAT: Automated Antenna Design and Tuning Tool"](https://ieeexplore.ieee.org/abstract/document/10289238) | <ul><li>Multi-EM simulation software unit testing started</li><li>binary grid-based genetic algorithm in official IEEE print</li> <li> ML work: neural networks, Bayesian framework, fuzzy logic controller testing. rule-engines are being used, but they're highly restrictive. Looking for alternatives.</li></ul> |
| Jan. 2024| ["Machine Learning Assisted Optimization Methods for Automated Antenna Design"](https://ieeexplore.ieee.org/abstract/document/10464597)       |  Data mining the 60,000+ rectangular patch antenna parameter sweep data collection to create rule-engines, explore SVM, and work towards an on-line fuzzy logic controller. Features a repository with tutorials at [2024-URSI-NRSM-1265](https://github.com/LC-Linkous/2024-URSI-NRSM-1265) |
| July 2024| ["Machine Learning Assisted Hyperparameter Tuning for Optimization"](https://ieeexplore.ieee.org/abstract/document/10632482)  | <ul><li>First shift over to PSO as an optimizer.</li><li>Focusing on exploring regression-based machine learning model</li><li> Presentation was the first mention of the 12 optimizers being integrated into AntennaCAT and the focus to offline training for initial hyperparameter values based on known problem dimensionality</li><li> The expanded [Objective Function Test Suite](https://github.com/LC-Linkous/objective_function_suite) has been released to go with this paper</li> |
| July/Aug 2024         | |  The collection, update, and release of the optimizer variations being integrated into AntennaCAT. These optimizers are stand-alone, but use state machine logic so that they can be integrated into AntennaCAT or other simulation software automation processes. Why these optimizers? They were common in literature, some are experimental, and some are a little bit silly. AntennaCAT is meant to be expanded and experimental. <ul><li>[pso_python](https://github.com/LC-Linkous/pso_python)</li> <li>[pso_basic](https://github.com/LC-Linkous/pso_python/tree/pso_basic)</li> <li>[pso_quantum](https://github.com/LC-Linkous/pso_python/tree/pso_quantum)</li> <li>[cat_swarm_python](https://github.com/LC-Linkous/cat_swarm_python)</li> <li>[sand_cat_python](https://github.com/LC-Linkous/cat_swarm_python/tree/sand_cat_python)</li> <li>[cat_swarm_quantum](https://github.com/LC-Linkous/cat_swarm_python/tree/cat_swarm_quantum)</li><li>[chicken_swarm_python](https://github.com/LC-Linkous/chicken_swarm_python)</li><li>[chicken_swarm_quantum](https://github.com/LC-Linkous/chicken_swarm_python/tree/chicken_swarm_quantum)</li> <li>[sweep_python](https://github.com/LC-Linkous/sweep_python), has alternate configs in base repo, not branches</li> <li>[bayesian optimization_python](https://github.com/LC-Linkous/bayesian_optimization_python)</li><li>[multi_glods_python](https://github.com/LC-Linkous/multi_glods_python)</li>                                  |
| Aug. 2024    |  ["Machine Learning Assisted Optimization for Calculation and Automated Tuning of Antennas"](https://scholarscompass.vcu.edu/etd/7841/)      | The dissertation on AntennaCAT, featuring documentation and references for the online, offline, and ML model dictionary choices.|

* see the [list of publications](Home#publications-and-related-projects) for full publication information 



Table 2: A Summary of Features from Major Code Releases
| Version | Documentation Reference |     Major Features        | 
|---------|-------------------------|---------------------------|
|  2024.0 | Features from 2022, 2023| <ul><li></li> </ul>       | 




# Electromagnetic Simulation Software Compatibility 
---



# Quick Start Guide
---

## I'm a Professional at GitHub and Everything Python
(same tutorial just further down the page)


## I'm New at This or Need a Refresher





# Downloading and Running AntennaCAT
---



# Settings
---



# Using AntennaCAT
---





# Design and Replication Studies
---

## Using the Calculator


## Using a Replication Study


## Importing an Existing Script


## Loading an Existing Project Path





# Optimizers
---













 


