This Getting Started Guide has details and examples to support getting started from scratch, so if you're an experienced programmer and GitHub guru you may want to start with the [Quick Start Guide section](Documentation#quick-start-guide) of the [Documentation page](Documentation).


**Table of Contents**
* [System Compatibility](Getting-Started-Guide#system-compatibility)
* [GitHub](Getting-Started-Guide#github)
  * [What is GitHub](Getting-Started-Guide#what-is-github)
  * [Do I Need An Account?](Getting-Started-Guide#do-i-need-an-account)
  * [Working with GitHub](Getting-Started-Guide#working-with-github)
* [IDE](Getting-Started-Guide#ide)
  * [What is an IDE?](Getting-Started-Guide#what-is-an-ide)
  * [Choosing an IDE](Getting-Started-Guide#choosing-an-ide)
* [Python](Getting-Started-Guide#python)
  * [Why Python?](Getting-Started-Guide#why-python)
  * [Working with Python](Getting-Started-Guide#working-with-python)
* [Downloading and Running AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat)
* [Next Steps](Getting-Started-Guide#next-steps)
* [Example Setup](Getting-Started-Guide#example-setup)
  * [Visual Studio Code Setup Walk Through](Getting-Started-Guide#visual-studio-code-setup-walk-through)



# System Compatibility 
--- 

AntennaCAT is currently only compatible with Windows OS. It has been tested with both Windows 10 and Windows 11. Earlier versions of Windows and Linux-based systems are likely incompatible with the current version of AntennaCAT. 



# GitHub
--- 
## What is GitHub

[GitHub](https://docs.github.com/en) is a web-based platform for version control and collaborative software development, built around Git, a distributed version control system. It allows developers to store, manage, and track code changes in repositories (repos). GitHub enables team collaboration by allowing users to fork (copy) projects, create branches for new features, and propose changes via pull requests. It’s used widely for personal projects, team collaboration, and open-source contributions across various programming languages.

In less technical terms, GitHub works a little like a library. Each project has its own bookshelf (repository) where all its files and documentation are stored. Just like authors can write and revise books, developers can create and modify code. Multiple authors can work on the same book, collaborating on different chapters. You can also share, download, and leave reviews, just like checking out an eBook to a Kindle. Except you get to keep any code you download forever. 

## Do I Need an Account?

You do not need an account to download code from publicly available repositories. The main AntennaCAT software releases are publicly available, and downloading the code without an account is covered in the [Downloading and Running AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat) section below.

If you want to contribute to the project or report bugs, you will need an account. You can start here on the [official signup page](https://github.com/signup) or refer to the [official GitHub documentation](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github). 


## Working with GitHub

You can work with GitHub as much (or as little) as you want with AntennaCAT. The code and documentation are hosted online, but AntennaCAT is designed to run locally. 

The following references are recommended for those that are interested in using GitHub in their own workflow:

* [The Main GitHub Documentation](https://docs.github.com/en)
* [Creating an Account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)
* [Customizing your Profile](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/customizing-your-profile/about-your-profile)
* [Getting Started with Git](https://docs.github.com/en/get-started/getting-started-with-git)
* [Cloning (copying) a Repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
* [Adding a File](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)


# IDE
---

# What is an IDE

An IDE (Integrated Development Environment) is a software application that provides developers with various tools to help developers write, test, and debug code more efficiently. It typically includes a code editor with features like syntax highlighting and auto-completion, a compiler or interpreter to execute the code, and a debugger to find and fix errors. IDEs are designed to streamline the development process with a single interface that provides an all-in-one workspace for coding, testing, and troubleshooting.

Additionally, most IDEs offer tools for build automation to simply compiling code, running tests, and version control integration (such as by using Git). Popular examples of IDEs include Visual Studio, IntelliJ IDEA, Eclipse, and PyCharm, each catering to different programming languages.

# Choosing an IDE

It is **extremely important** to match your IDE to your programming language. Some IDEs are designed for a single language, while others have multiple language plug-ins available. For instance, IntelliJ IDEA is Java-focused and PyCharm works with Python. 

AntennaCAT was developed using Visual Studio Code, so that is the suggested IDE for this project. Other Python-supporting IDEs should be compatible without issue, but this has not been tested. 

# Python
---
## Why Python?

There is no specific reason AntennaCAT is written in Python. AntennaCAT does not rely on any specific EM Simulation Software integration libraries. Currently AntennaCAT remains in Python out of convenience for the development. No major rewrites are planned for the immediate future. 


## Working with Python

Refer to your specific IDE for requirements to integrate Python. When working locally, typically you will need to download and install Python from the official website onto your local machine.

The latest Python releases are [available from python.org](https://www.python.org/downloads/)

AntennaCAT was developed with Python 3.9 and has not been tested with backwards compatibility.  

For an example of how to download and setup Python in Visual Studio Code, refer to the [Visual Studio Code Setup Walk Through](Getting-Started-Guide#visual-studio-code-setup-walk-through) below.



# Downloading and Running AntennaCAT
---

## Downloading AntennaCAT

AntennaCAT can be downloaded locally either as a .zip folder, or cloning the repository with Git.

If you do not have a GitHub account, or do not want to login, you can [start from here](Downloading Code as a Zip Folder)





If you don't have a GitHub account, you can still download the code as a .zip folder and open it in your favorite IDE.
* If you aren't sure what an IDE is, please refer to [this section in the Getting Started Guide](Getting-Started-Guide#what-is-an-ide).


If you aren't sure how to set up an IDE with Python or install requirements, refer to our [Getting Started Guide](Getting-Started-Guide):
* [Working with Python](Getting-Started-Guide#working-with-python)
* An example for [setting up and configuring Visual Studio Code](Getting-Started-Guide#visual-studio-code-setup-walk-through)


If you need help importing downloaded code into the IDE:
* See the 'importing project code' in the [Download and Run AntennaCAT](Getting-Started-Guide#downloading-and-running-antennacat) section.




### Downloading Code as a Zip Folder






**Cloning the Repository**
(a.k.a downloading the code using Git)



# Next Steps
---

To experiment on your own, check out the following [Guides and Tutorials](Guides-and-Tutorials):
* [Creating a New Project](Create-New-Project)
* [Settings Guide](AntennaCAT-Settings-Guide)
* [Design Guide](AntennaCAT-Design-Guide)
  * [Internal Calculator](Internal-Calculator)
  * [Replication Study](Replication-Studies)
  * [How to Import an Existing Script or Project](Import-and-Load)
* [Simulation Guide](AntennaCAT-Simulation-Guide)
* [Batch Data Collection Guide](AntennaCAT-Batch-Data-Guide)
* [Optimization Guide](AntennaCAT-Optimization-Guide)


# Example Setup
---
## Visual Studio Code Setup Walk Through





