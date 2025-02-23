

**Table of Contents**
* [Updates](#updates)
  * [Initial Release](#initial-release)
* [Errata](#errata)


# Updates
---

<p align="center">
 <img src="imgs/icons_and_logos/construction_icon.png" height="150" >
</p>


The following subsections are organized such that the updates are in chronological order from the first, initial public release of the code.


## Initial Release
Date: Noveber 26, 2024
Version: 2024.0

## Live Release Notes

### 2024

**November**
* Minor changes to optimizers with the change from Python 3.9 to Python 3.12
* Update to the AntennaCalculator because of pcb-tools-extension library issue
  * See the [AntennaCalculator README](https://github.com/LC-Linkous/AntennaCalculator) for details
* Update to cat swarm repo to reflect the state machine changes
  * See the [Cat Swarm Python repo](https://github.com/LC-Linkous/cat_swarm_python) for details 
* Re-release of the quantum inspired optimizers with the cosmetic UI updates
  
**December**
* README updates for optimizers, supporting repos
* Wiki updates + documentation updates for HOWTO guides
  * [Documentation](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Documentation)
  * [Guides and Tutorials](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Guides-and-Tutorials)
  * [Getting Started Guide](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Getting-Started-Guide)
  * Image path updates for wiki to remove external image links
* Optimizer updates:
  * Bayesian optimizer has been updated with more detailed feedback for surrogate model errors/setup
  * Indexing with the generation counter for the chicken swarm optimizers now matches across all repositories (typo fixed)
  * Several variations to optimizers are being added to unit testing repos, but are NOT integrated into AntennaCAT yet
* Ended on verision 2024.2

### 2025

**January & February**
* 2024.2 -> 2025.0
* Links, supporting repos, and image editing for GUI features.
* Wiki updates + documentation updates for HOWTO guides, general info
  * [Home](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki)
  * [Documentation](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Documentation)
  * [Guides and Tutorials](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Guides-and-Tutorials)
  * [Getting Started Guide](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Getting-Started-Guide)
  * [Replication Studies](https://github.com/LC-Linkous/AntennaCalculationAutotuningTool/wiki/Replication-Studies)

  * Image path updates for wiki to remove external image links
* Optimizer updates:
  * Spell check for internal version and supporting repos
  * Added a second chicken swarm optimizer. So now there is the original chicken swarm and the 2015 improved chicken swarm
  * Surrogate model integration into public AntennaCAT repo
  * Optimizer arg pass reformat to match recent lit updates
* GUI:
  * Added scroll bar for replication study windows to prevent issue where boxes/replicate button are not visible on some systems
  * Updated draw library for more complex geometry bend/shape/scale options in-progress and integration starting
  * Save functionality updates in progress, but will be released in full when surrogate models are reintegrated
    * Updated JSON format being used to be more update friendly with feature integration and optimizer additions
* Replication studies
  * Replciation study set of 12 designs released in 2025.0


# Errata
---

There are no errata as of yet.



# Known Issues
---


<p align="center">
 <img src="imgs/icons_and_logos/construction_icon.png" height="150" >
</p>


