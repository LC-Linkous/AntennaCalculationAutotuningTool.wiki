
This is the main landing page for the AntennaCAT guides and tutorial collection. Refer to the Table of Contents below for current topics and reference materials.


**Table of Contents**
* [Release Version Notes](Guides-and-Tutorials#release-version-notes)
* [Using Simulation Software with AntennaCAT](Guides-and-Tutorials#using-simulation-software-with-antennacat)
* [Downloading and Running AntennaCAT](Guides-and-Tutorials#downloading-and-running-antennacat)
* [Using AntennaCAT](Guides-and-Tutorials#using-antennacat)
  * [New Project](Guides-and-Tutorials#new-project)
  * [Settings](Guides-and-Tutorials#settings)
  * [Design, Calculation, Replication](Guides-and-Tutorials#design-calculation-replication)
  * [Importing and Existing Script or Project](Guides-and-Tutorials#import-an-existing-script-or-project)
  * [Simulation Settings](Guides-and-Tutorials#simulation-settings)
  * [Batch Data Collection](Guides-and-Tutorials#batch-data-collection)
  * [Optimization](Guides-and-Tutorials#optimization)
* [Video Tutorials](Guides-and-Tutorials#video-tutorials)
* [Other References]((Guides-and-Tutorials#other-references)




# Release Version Notes
---

Information on past and current versions of AntennaCAT are available on the [Documents page](Documentation#official-releases).



# Using Simulation Software with AntennaCAT
--- 

## Compatible Software
Refer to the [official release notes](Documentation#official-releases) on the Documents page for the current integration progress. 

## EM Simulation Software Licenses 
AntennaCAT does NOT provide access or licenses to compatible EM simulation software suites. Licenses must be purchased by the user (or university, business, etc.)


## Server and Cluster Support
AntennaCAT might run on clusters or remote servers depending on your individual setup. However, there are two things that work against this:

1. AntennaCAT is a GUI-based application, so it is not designed to run on a headless/terminal-based setup.
2. Some EM simulation software suites require specific licenses to be used for clusters, and AntennaCAT has not been tested nor designed for these.

You are welcome to experiment, or add your own functionality to AntennaCAT, but these features are not currently supported or in development.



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
---

## New Project


## Settings
* [Settings Guide](AntennaCAT-Settings-Guide)

## Design, Calculation, Replication
* [Design Guide](AntennaCAT-Design-Guide)
  * [Internal Calculator](Internal-Calculator)
  * [Replication Study](Replication-Studies)
  * [How to Import an Existing Script or Project](Import-and-Load)

## Import an Existing Script or Project
  * [How to Import an Existing Script or Project](Import-and-Load)

## Simulation Settings

* [Simulation Guide](AntennaCAT-Simulation-Guide)

## Batch Data Collection


* [Batch Data Collection Guide](AntennaCAT-Batch-Data-Guide)

## Optimization
* [Optimization Guide](AntennaCAT-Optimization-Guide)




# Video Tutorials
---






# Other References
---



