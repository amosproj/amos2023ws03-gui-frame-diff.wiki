# Introduction
This is the user documentation for the _amos2023ws03-gui-frame-diff_ project, which is a tool meant for analyzing and presenting differences of various video files.
The aim of this user documentation is to allow users to properly set up and utilize the software.

# Getting Started
The whole project can be obtained by downloading the latest stable [release](https://github.com/amosproj/amos2023ws03-gui-frame-diff/releases).
The zipped file contains the source code.
Building and running the different modules on their own is dependent on a `gradle` installation.
Please refer to the [build/deploy documentation](https://github.com/amosproj/amos2023ws03-gui-frame-diff/wiki/Build-Documentation) for a step-by-step guide on building the individual modules.

# Overview
As stated on the home page, the software consists of three modules, which are used in their own way.

# Using Library 1 (Video Generator)
Library 1 is a standalone `kotlin` library which can be imported and used in other projects. It is implemented to be compatible with an android application, and it can be optimized for availability on different operating systems as well.

The main functionality of the library is to bundle various images into a single video file. Therefore, the `VideoGenerator` class has to be invoked with a user-specified output path.
Afterward, the user can invoke the generator's function `loadFrame` with the image as a `ByteArray` and the dimension of the image as `width` and `height`. This way any number of images can be added to the video.
After completing the generation the file has to be saved, this is accomplished by calling the function `save` which stops the generator.

# Using Library 2 (Difference Generator)
Library 2 is also a standalone `kotlin` library which can be imported and then used in other projects.

The most prominent class is the `DifferenceGenerator`. On creation, the paths for the two to be compared videos have to be provided, as well as a path to the (not yet existing) output file and an optional path to a mask.
The mask is a transparent optional image which can be partially colored to exclude areas from the difference computation.
The workflow of this class is as follows:

1. Initialization: Create an instance of the `DifferenceGenerator` class, passing the paths to the two videos you want to compare, as well as the path where the output video should be saved. You also need to provide an alignment algorithm which is used in comparing the video frames. Optionally, you can also specify a path to a mask file.
2. Validation: Upon initialization, the `DifferenceGenerator` will automatically validate the codec of your video files. If either video does not use a lossless codec, an exception will be thrown. It also ensures that both videos have the same dimensions.
3. Generating the Difference Video: Once the `DifferenceGenerator` instance has been created, it will automatically generate the difference video. If you have initialized the class with a mask, it will be applied to all frames. The output, a video highlighting the differences between the two input videos, is saved to the outputPath. The frames in the difference video will reflect one of these types:
- Only blue pixels: a frame was deleted (only in first video)
- Only green pixels: a frame was inserted (only in second video)
- Red and black pixels: a frame was modified (both videos contain the frame), red pixels symbolized differences

The algorithm which is used for the computation can be configured via the `AlignmentAlgorithm` interface. Usable algorithms are located inside the `algorithms` directory.

Acceptable codecs for the input videos can also be configured inside the corresponding file.


# Using the Graphical User Interface (GUI)
The Graphical User Interface which is part of this project is written in compose multiplatform.
It is meant to utilize Library 2 and therefore compute the differences between two videos and display them for interactive evaluation.

The application consists out of several screens:
The first screen provides two steps. First, selecting and loading of two videos and second, triggering the difference computation.
After the computation using the Library 2 is finished, a new screen is shown in which the user can evaluate the differences.

In this screen the two original videos are depicted side-by-side with the differences video shown in between them.
The user can step through the videos frame by frame to review the differences.
There is also the possibility to play the videos side-by-side and pause them again.

# Legal Information
The entire project is under MIT license and therefore open to and free of use.