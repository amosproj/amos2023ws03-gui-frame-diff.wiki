# Introduction
This is the user documentation for the _amos2023ws03-gui-frame-diff_ project, which is a tool meant for analyzing and presenting differences of various video files.
The aim of this user documentation is to enable the possible users of the software to properly setup and utilize it.

# Getting Started
The whole project can be obtained by downloading the latest stable [release](https://github.com/amosproj/amos2023ws03-gui-frame-diff/releases).
The zipped file contains the source code which can then be used further.
Building and running the different modules on their own is dependent on a gradle installation.
Please refer to the [build/deploy documentation](https://github.com/amosproj/amos2023ws03-gui-frame-diff/wiki/Build-Documentation) for a step-by-step guide on building the individual modules.

# Overview
As stated on the home page, the software consists of three modules, which each are used in it's own way.

# Using Library 1 (Video Generator)
Library 1 is a standalone kotlin library which can be imported into and then used in other projects. It is implemented in a way to be compatible for use inside an android application but can be optimized to be available for different operating systems as well.

The main functionality of the library is to bundle various images into a video file. Therefore the VideoGenerator class has to be invoked with a user specified output path.
Afterwards the user can invoke the generators function _loadFrame_ with the image as a ByteArray and the dimension of the image as _width_ and _height_. This way any number of images can be added to the video.
For completing the work on the video and therefore saving the file to disk, the function _save_ has to be called to stop the generator.

# Using Library 2 (Difference Generator)
Library 2 is also a standalone kotlin library which can be imported into and then used in other projects.

The most prominent class is the _DifferenceGenerator_. On construction the paths for the two to be compared videos have to be provided as well as a path to the (not yet existing) output file and an optional path to a mask. tbd



# Using the Graphical User Interface (GUI)
The Graphical User Interface which is part of this project is written in compose multiplatform.
It is meant to utilize Library 2 and therefore compute the differences between two videos and display them for interactive evaluation.

The application consists out of several screens:
The first screen provides the possibility to select and load two videos and trigger the process for computing the differences.
After the computation by using the capabilities of Library 2 is finished a new screen is shown in which the user can evaluate the differences.

In this screen the two original videos are depicted side-by-side with the differences in a seperated video in between.
The user can step through the videos frame by frame to review the differences between the videos with the help of the difference video.
There is also the possibility to play the videos side-by-side and pause them again.

# Legal Information
The entire project is under MIT license and therefore open to and free of use.