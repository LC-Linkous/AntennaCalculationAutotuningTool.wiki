This is the primary documentation page for the AntennaCAT software suite. To keep information centralized, this page collects references and links to other Wiki pages together in the sections outlined by the Table of Contents below.

---

**Table of Contents**
* [What is AntennaCAT?](Documentation#what-is-antennacat)
* [Official Releases](Documentation#official-releases)
* [Electromagnetic Simulation Software Licenses](Documentation#electromagnetic-simulation-software-licenses)
* [Quick Start Guide](Documentation#quick-start-guide)
* [Downloading and Running AntennaCAT](Documentation#downloading-and-running-antennacat)
  * [Using AntennaCAT](Documentation#using-antennacat)
  * [Running AntennaCAT](Documentation#running-antennacat)
* [Using AntennaCAT](Documentation#using-antennacat)
* [Associated Repositories](Documentation#associated-repositories)
  * [Optimizers](Documentation#optimizers)
* [Publications and Related Projects](Documentation#publications-and-related-projects)
  * [Dissertation](Documentation#dissertation)
  * [Other Publications](Documentation#other-publications)


# What is AntennaCAT?
---

<p align="center">
 <img src="imgs/icons_and_logos/transparent-antennaCAT-logo.png" height="200" >
</p>


The Antenna Calculation and Autotuning Tool (AntennaCAT) software suite is a comprehensive implementation of machine learning to automate, evaluate, and optimize the antenna design process using EM simulation software. It utilizes a combined antenna designer pre-loaded with replication studies and internal calculator to accelerate the CAD construction and EM simulation of several common topologies, while eliminating model disparity for automated data collection. In particular, this work includes the capability to create and export structured datasets from the aforementioned EM software for iterative improvement and includes an expandable selection of optimizers. AntennaCAT is designed with three things in mind: accessibility, adaptability, and experimentation. 

This documentation includes the basics for downloading and getting started with AntennaCAT, using the advanced features, and how AntennaCAT works on the backend. It has been broken up into multiple Wiki pages, including guides and tutorials, videos, and a series of blog posts. Publication references, including the September 2024 dissertation on AntennaCAT are linked at the [bottom of this page](Documentation#dissertation)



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
| July/Aug 2024         | |  The collection, update, and release of the optimizer variations being integrated into AntennaCAT. These optimizers are stand-alone, but use state machine logic so that they can be integrated into AntennaCAT or other simulation software automation processes. Why these optimizers? They were common in literature, some are experimental, and some are a little bit silly. AntennaCAT is meant to be expanded and experimental. <ul><li>[pso_python](https://github.com/LC-Linkous/pso_python)</li> <li>[pso_basic](https://github.com/LC-Linkous/pso_python/tree/pso_basic)</li> <li>[pso_quantum](https://github.com/LC-Linkous/pso_python/tree/pso_quantum)</li> <li>[cat_swarm_python](https://github.com/LC-Linkous/cat_swarm_python)</li> <li>[sand_cat_python](https://github.com/LC-Linkous/cat_swarm_python/tree/sand_cat_python)</li> <li>[cat_swarm_quantum](https://github.com/LC-Linkous/cat_swarm_python/tree/cat_swarm_quantum)</li><li>[chicken_swarm_python](https://github.com/LC-Linkous/chicken_swarm_python)</li><li>[chicken_swarm_quantum](https://github.com/LC-Linkous/chicken_swarm_python/tree/chicken_swarm_quantum)</li> <li>[sweep_python](https://github.com/LC-Linkous/sweep_python), has alternate configs in base repo, not branches</li> <li>[Bayesian optimization_python](https://github.com/LC-Linkous/bayesian_optimization_python)</li><li>[multi_glods_python](https://github.com/LC-Linkous/multi_glods_python)</li>                                  |
| Aug. 2024    |  ["Machine Learning Assisted Optimization for Calculation and Automated Tuning of Antennas"](https://scholarscompass.vcu.edu/etd/7841/)      | The dissertation on AntennaCAT, featuring documentation and references for the online, offline, and ML model dictionary choices.|

* see the [list of publications](Documentation#publications-and-related-projects) for full publication information 


Table 2: A Summary of Features from Major Code Releases
| Version | Documentation Reference |     Major Features        |
|---------|-------------------------|---------------------------|
|  2024.0 | Features from 2022, 2023| <ul><li>Ansys HFSS integration</li><li>Design: Calculator and a subset of the replication studies</li><li>Simulation: Full HFSS integration</li><li>Batch: Full batch data collection</li><li>Optimizer: Full optimizer integration, does NOT include the hyperparameter prediction "help me choose"</li><li> NOTE: for V2024.0 there is limited save/open file compatibility and limited "help me choose" optimizer ML integration because we're doing several quick roll outs. It would take longer to remove features from the current versions of these to make them compatible with old AntennaCAT versions than to do the actual staggered-update roll outs. </li> |
|  2024.1 |  Features from 2023   |  <ul> <li>Primarily UI cleanup, debug print statement removal, addressing some interface bugs with different Windows systems</li>  |
|  2024.2 | --   |   <ul> <li>Added another [Chicken Swarm Optimizer](https://github.com/LC-Linkous/chicken_swarm_python/tree/improved_chicken_swarm). Preparation for fully implemented save utility. Major documentation updates. </li> commit SHA: 7af4d75067222009228fd677d57672d6a9ca1a28 |  <li> </li>       |  
|  2025.0 | All core AntennaCAT features released (HFSS only)    |<ul> <li> The 12 topology replication set. </li><li>  All optimizers integrated fully with the GUI.  </li><li> UI fixes, some cosmetic elements, backend error checking (the not-fun alpha testing bugs getting squashed). </li><li>commit SHA: fc73cdbb409d9ea20858331a6bc67eb92d888a22</li> </ul> |  <li> </li>       |  
|  2025.1 |      |           | 
|  2025.2 |      |           |


## Optimizer Compatibility 

This section contains a brief summary of known compatibility between AntennaCAT and tested EM Simulation Software.


As of Jan. 2025, AntennaCAT is fully compatible with Ansys HFSS, and has been tested with Feko and CST. The replication studies are complete, and much of the analysis functionality exists. However, Feko and CST have not been tested fully with the optimizer set or surrogate modeling. As this is a core feature of AntennaCAT, the Feko and CST integration will not be released until testing has finished.



Table 3: A Summary of EM Simulation Compatibility  from Major Code Releases
| AntennaCAT Version |     HFSS     |     Feko      |     CST    |
|--------------------|--------------|---------------|------------|
|  2024.0            |  2022,2023   |    2022.1*    |    2022*   |
|  2025.0            |  2022-2024   |    2022.1*    |    2022*   |
|  2025.2            |  2022-2024   |    2022.1*    |    2022*   |


*The 2022 versions of Feko and CST EM Simulation software suites were used for development of the current scripting templates for those software. Final pre-release testing will be done on the most recent release of the software versions at the time of the AntennaCAT update. 

<br>

AntennaCAT publications previous to 2024 also mention COMSOL and Empire. Integration with these optimizers are still under development, and will be released after the Feko and CST updates. This decision was made in order to streamline the development and versioning process.




# Electromagnetic Simulation Software Licenses
---

AntennaCAT takes a modular, template-based approach to script generation and software integration rather than using specific software APIs. This makes it compatible with several popular EM simulation software. AntennaCAT was developed with full Ansys HFSS integration, though other software was unit-tested and the template process mapped out to make integration faster. Refer to the [past release information](#past-releases) for supported EM simulation software integration.

To run AntennaCAT, you must have a valid software license to run your selected EM simulation software. AntennaCAT does NOT provide a license (the AntennaCAT software suite is provided as-is), and while AntennaCAT can track its own license usage, it does NOT check your system for available licenses.

Theoretically, AntennaCAT can be used with cluster licenses and on remote servers. However, as AntennaCAT is a GUI-based program, it cannot be operated via CLI. 


# Quick Start Guide
---

"Quick start" on a GitHub project is a little like a "choose your own adventure" book. This section will link you to the appropriate section in one of the guides based on what you want to with the AntennaCAT software suite. 

## **I want to Download and Run AntennaCAT**

Easy enough! There's 3 things you need:
   * An IDE that runs Python
   * The EM simulation software license for the software you'll use
   * The downloaded AntennaCAT code

If you're a professional at GitHub and everything Python, refer to the README for installing the requirements & the program entry point.

If you're new at this or need a refresher, check out the following sections in the [Getting Started Guide](Getting-Started-Guide):
* An IDE that runs Python
  * I don't know what an IDE is. 
    * [Start Here](Getting-Started-Guide#what-is-an-ide)
  * I've never used Python. 
    * Read the [Choosing an IDE](Getting-Started-Guide#choosing-an-ide) section, and then the [Working with Python](Getting-Started-Guide#working-with-python) section.
    * If you are unsure about IDE setup, refer to our guide on [setting up Visual Studio Code for Python](Getting-Started-Guide#visual-studio-code-setup-walk-through).
  * I need help with all of this.
    * Start by reading the [Getting Started Guide](Getting-Started-Guide) and following the [Visual Studio Code Setup Walk Through](Getting-Started-Guide#visual-studio-code-setup-walk-through) for setup.
    * Then, start with [Using AntennaCAT](Documentation#using-AntennaCAT) below.
* The EM simulation software license
  * AntennaCAT does not provide any software licenses. You must purchase a license for your preferred EM simulation software.
  * Refer to the [Past Releases](Documentation#past-releases) section for current integration progress.
  * The downloaded AntennaCAT code.
    * Refer to the [Downloading and Running AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat) section in the Getting Started Guide. 

## **Contributing to AntennaCAT**

<p align="center">
 <img src="imgs/icons_and_logos/construction_icon.png" height="150" >
</p>

Under construction!

We deeply appreciate your interest in contributing to AntennaCAT. Right now we're getting through the official first code release and documentation, so please be patient. 

# Downloading and Running AntennaCAT
---

Full instructions on how to [Download and Run AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat) are on the [Getting Started Guide](Getting-Started-Guide).

If you don't have a GitHub account, you can still download the code as a .zip folder and open it in your favorite IDE.
* If you aren't sure what an IDE is, please refer to [this section in the Getting Started Guide](Getting-Started-Guide#what-is-an-ide).

If you aren't sure how to set up an IDE with Python or install requirements, refer to our [Getting Started Guide](Getting-Started-Guide):
* [Working with Python](Getting-Started-Guide#working-with-python)
* An example for [setting up and configuring Visual Studio Code](Getting-Started-Guide#visual-studio-code-setup-walk-through)

If you need help importing downloaded code into the IDE:
* See the 'importing project code' in the [Download and Run AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat) section.

## Running AntennaCAT

The simplified project structure is shown below.  Full file structure will be updated in the documentation for future collaboration efforts. 
```python
.
├── AntennaCalculationAndAutotuning
|
├── .src                                # dir for source code of AntennaCAT
│   │
│   ├── ...                             # root of the project code.
│   │
│   └── main.py                         # main program file. The project entry point.
|
├── README.md                           # this README
└── requirements.txt                    #project requirement minimum
```


AntennaCAT and derivatives should be run from main.py, either in an IDE or with the command 'python main.py' in a terminal. 

While there are unit testing artifacts in some code files, entry at other points in the program will cause some features to not work. 

It is recommended to run AntennaCAT in a virtual environment, but it is not a requirement. 


# Using AntennaCAT

The following are a selection of 'getting started' guides from the [Guides and Tutorials](Guides-and-Tutorials) page:

* [Settings Guide](AntennaCAT-Settings-Guide)
* [Design Guide](AntennaCAT-Design-Guide)
  * [Internal Calculator](Internal-Calculator)
  * [Replication Study](Replication-Studies)
  * [How to Import an Existing Script or Project](Import-and-Load)
* [Simulation Guide](AntennaCAT-Simulation-Guide)
* [Batch Data Collection Guide](AntennaCAT-Batch-Data-Guide)
* [Optimization Guide](AntennaCAT-Optimization-Guide)

# Associated Repositories
---

## Optimizers

All optimizers integrated in AntennaCAT have stand-alone versions available for testing. Additionally, the [Objective Function Test Suite](https://github.com/LC-Linkous/objective_function_suite) used to test these optimizers is now public. 

| Base Optimizer | Alternate Version | Quantum-Inspired Optimizer | Surrogate Model Version |
| ------------- | ------------- | ------------- |------------- |
| [pso_python](https://github.com/LC-Linkous/pso_python) | [pso_basic](https://github.com/LC-Linkous/pso_python/tree/pso_basic) | [pso_quantum](https://github.com/LC-Linkous/pso_python/tree/pso_quantum)  | all versions are options in [surrogate_model_optimization](https://github.com/LC-Linkous/surrogate_model_optimization)|
| [cat_swarm_python](https://github.com/LC-Linkous/cat_swarm_python) | [sand_cat_python](https://github.com/LC-Linkous/cat_swarm_python/tree/sand_cat_python)| [cat_swarm_quantum](https://github.com/LC-Linkous/cat_swarm_python/tree/cat_swarm_quantum) |all versions are options in [surrogate_model_optimization](https://github.com/LC-Linkous/surrogate_model_optimization) |
| [chicken_swarm_python](https://github.com/LC-Linkous/chicken_swarm_python) | [2015_improved_chicken_swarm](https://github.com/LC-Linkous/chicken_swarm_python/tree/improved_chicken_swarm) <br>2022 improved chicken swarm| [chicken_swarm_quantum](https://github.com/LC-Linkous/chicken_swarm_python/tree/chicken_swarm_quantum)  | all versions are options in [surrogate_model_optimization](https://github.com/LC-Linkous/surrogate_model_optimization)|
| [sweep_python](https://github.com/LC-Linkous/sweep_python)  | *alternates in base repo | -  | - |
| [bayesian optimization_python](https://github.com/LC-Linkous/bayesian_optimization_python)  | -| - | *interchangeable surrogate models <br> included in base repo |
| [multi_glods_python](https://github.com/LC-Linkous/multi_glods_python)|   <br>   | - | multiGLODS option in [surrogate_model_optimization](https://github.com/LC-Linkous/surrogate_model_optimization)|



# Publications and Related Projects
---

<p align="center">
 <img src="imgs/icons_and_logos/publications_icon.png" height="150" >
</p>

This section lists publications and presentations that on materials that have done into the development of AntennaCAT rather than an exhaustive list of all publications that used or mentioned AntennaCAT in early development. 


## Dissertation

This is the 2024 dissertation with documented work and current progress of AntennaCAT:

> [1] L. Linkous, “Machine Learning Assisted Optimization for Calculation and Automated Tuning of Antennas,” VCU Scholars Compass, 2024. https://scholarscompass.vcu.edu/etd/7841/ (accessed Oct. 21, 2024).


## Other Publications

**AntennaCAT first appeared in these conference papers:**

> [2] L. Linkous, E. Karincic, J. Lundquist and E. Topsakal, "Automated Antenna Calculation, Design and Tuning Tool for HFSS," 2023 United States National Committee of URSI National Radio Science Meeting (USNC-URSI NRSM), Boulder, CO, USA, 2023, pp. 229-230, doi: 10.23919/USNC-URSINRSM57470.2023.10043119. [Online:] https://ieeexplore.ieee.org/abstract/document/10043119

> [3]  E. Karincic, L. Linkous, and E. Topsakal , "Generalized Machine-Learning Particle Swarm Optimization Antennas for CBRS," 2023 United States National Committee of URSI National Radio Science Meeting (USNC-URSI NRSM), Boulder, CO, USA, 2023 https://www.usnc-ursi-archive.org/nrsm/2023/papers/1065.pdf. 1-page, non-indexed but presented.

> [4] L. Linkous, J. Lundquist and E. Topsakal, "AntennaCAT: Automated Antenna Design and Tuning Tool," 2023 IEEE USNC-URSI Radio Science Meeting (Joint with AP-S Symposium), Portland, OR, USA, 2023, pp. 89-90, doi: 10.23919/USNC-URSI54200.2023.10289238. [Online:] https://ieeexplore.ieee.org/abstract/document/10289238

**The following papers were part of the data collection and ML work that went into what would become the Hyperparameter Prediction Network & Dictionary:**

> [5] L. Linkous and E. Topsakal, "Machine Learning Assisted Optimization Methods for Automated Antenna Design," 2024 United States National Committee of URSI National Radio Science Meeting (USNC-URSI NRSM), Boulder, CO, USA, 2024, pp. 377-378, doi: 10.23919/USNC-URSINRSM60317.2024.10464597. [Online:] https://ieeexplore.ieee.org/abstract/document/10464597

> [6] L. Linkous, J. Lundquist, M. Suche and E. Topsakal, "Machine Learning Assisted Hyperparameter Tuning for Optimization," 2024 IEEE INC-USNC-URSI Radio Science Meeting (Joint with AP-S Symposium), Florence, Italy, 2024, pp. 107-108, doi: 10.23919/INC-USNC-URSI61303.2024.10632482. [Online:] https://ieeexplore.ieee.org/abstract/document/10632482

**The Antenna Calculator was first debuted at DEF CON 30, and then as an ASEE-presented teaching tool:**

> [7] ["DEF CON 30 RF Village - Erwin Karincic - Have a SDR? - Design and make your own antennas" PDF link](https://github.com/Dollarhyde/AntennaCalculator/blob/main/Have%20a%20Software%20Defined%20Radio%20-%20Design%20and%20make%20your%20own%20antennas.pdf), and [Dollarhyde's AntennaCalculator](https://github.com/Dollarhyde/AntennaCalculator)

> [8] E. Karincic, E. Topsakal, and L. Linkous. "Patch Antenna Calculations and Fabrication Made Simple for Cyber Security Research," 2023 ASEE Annual Conference & Exposition, Baltimore , Maryland, 2023, June. ASEE Conferences, 2023. [Online:] https://peer.asee.org/43974

