
This is the main landing page for the AntennaCAT guides and tutorial collection. Refer to the Table of Contents below for current topics and reference materials.


**Table of Contents**
* [Release Version Notes](Guides-and-Tutorials#release-version-notes)
* [Using Simulation Software with AntennaCAT](Guides-and-Tutorials#using-simulation-software-with-antennacat)
* [Getting Started](Guides-and-Tutorials#getting-started)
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
* [Other References](Guides-and-Tutorials#other-references)



# Release Version Notes
---

Information on past and current versions of AntennaCAT are available on the [Documents page](Documentation#official-releases).
<br>

# Using Simulation Software with AntennaCAT
--- 

<br>

### **Compatible Software**
Refer to the [official release notes](Documentation#official-releases) on the Documents page for the current integration progress. 

<br>

### **EM Simulation Software Licenses** 
AntennaCAT does NOT provide access or licenses to compatible EM simulation software suites. Licenses must be purchased by the user (or university, business, etc.)

<br>

### **Server and Cluster Support**
AntennaCAT may run on clusters or remote servers depending on your individual setup. However, there are two things that work against this:

1. AntennaCAT is a GUI-based application, so it is not designed to run on a headless/terminal-based setup.
2. Some EM simulation software suites require specific licenses to be used for clusters, and AntennaCAT has not been tested nor designed for these.

You are welcome to experiment, or add your own functionality to AntennaCAT, but these features are not currently natively supported or in development.

<br><br>


# Getting Started

Full instructions on how to [Download and Run AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat) are on the [Getting Started Guide](Getting-Started-Guide).

For more specific guides and tutorials, refer to subsections on this page.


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

<br><br>

# Using AntennaCAT
---
<p align="center">
 <img src="imgs/icons_and_logos/construction_icon.png" height="150" >
</p>

Under construction!


<br><br>
## New Project

* [Creating a New Project](Create-New-Project)

<br><br>
## Load and Save Projects

* [Loading and Saving Projects](Loading-and-Saving-Projects)

<br><br>
## Settings

* [Settings Guide](AntennaCAT-Settings-Guide)

<br><br>
## Design, Calculation, Replication

* [Design Guide](AntennaCAT-Design-Guide)
  * [Internal Calculator](Internal-Calculator)
  * [Replication Study](Replication-Studies)
  * [How to Import an Existing Script or Project](Import-and-Load)

<br><br>
## Import an Existing Script or Project

  * [How to Import an Existing Script or Project](Import-and-Load)

<br><br>
## Simulation Settings

* [Simulation Guide](AntennaCAT-Simulation-Guide)

<br><br>
## Batch Data Collection


* [Batch Data Collection Guide](AntennaCAT-Batch-Data-Guide)

<br><br>
## Optimization

* [Optimization Guide](AntennaCAT-Optimization-Guide)



<br><br><br>
# Video Tutorials
---

<p align="center">
 <img src="imgs/icons_and_logos/construction_icon.png" height="150" >
</p>

Under construction!

<br><br>


<br><br>
# List of All Guides and Tutorials
---
<br><br>

* [Main Documentation Page](Documentation)
* [Getting Started Guide](Getting-Started-Guide)
* [Visual Studio Code Guide](Visual-Studio-Code-Guide)
* [Using AntennaCAT](Guides-and-Tutorials#using-antennacat)
  * [Creating a New Project](Create-New-Project)
  * [Loading and Saving Projects](Loading-and-Saving-Projects)
  * [Settings Guide](AntennaCAT-Settings-Guide)
  * [Design Guide](AntennaCAT-Design-Guide)
    * [Internal Calculator](Internal-Calculator)
    * [Replication Study](Replication-Studies)
    * [How to Import an Existing Script or Project](Import-and-Load)
  * [Simulation Guide](AntennaCAT-Simulation-Guide)
  * [Batch Data Collection Guide](AntennaCAT-Batch-Data-Guide)
  * [Optimization Guide](AntennaCAT-Optimization-Guide)
* [Working with AntennaCAT Code](AntennaCAT-Project-Organization)




<br><br>
# Other References
---

<br><br>


