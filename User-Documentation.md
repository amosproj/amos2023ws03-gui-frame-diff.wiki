# Introduction

Welcome to the user documentation for the _amos2023ws03-gui-frame-diff_ project. This tool is designed for analyzing and presenting differences in various video files. The purpose of this documentation is to guide users through the setup and utilization of the software.

# Getting Started

To get started, download the latest stable [release](https://github.com/amosproj/amos2023ws03-gui-frame-diff/releases). The zipped file contains the source code. Building and running the modules individually depends on having a `gradle` installation. Refer to the [build/deploy documentation](https://github.com/amosproj/amos2023ws03-gui-frame-diff/wiki/Build-Documentation) for a step-by-step guide on building the individual modules.

# Overview

The software comprises three modules, each serving a specific purpose.

# Using Library 1 (Video Generator)

Library 1 is a standalone `kotlin` library designed for compatibility with Android applications and various operating systems.

1. **Video Generation:**
   - Invoke the `VideoGenerator` class with a user-specified output path.
   - Use the `loadFrame` function to add images to the video.
   - Save the generated video using the `save` function.

# Using Library 2 (Difference Generator)

Library 2 is another standalone `kotlin` library for video difference analysis.

1. **Initialization:**
   - Create an `AlignmentAlgorithm` or use an instance of the `Gotoh` Algorithm.
        - `Gotoh` requires a metric (e.g `PixelCountMetric`), gapOpenPenalty and gapExtensionPenalty. 
   - Create an instance of the `DifferenceGenerator` class, specifying paths to the videos, the output file path, the Alignment Algorithm and an optional mask.
2. **Validation:**
   - The `DifferenceGenerator` automatically validates video codecs and ensures equal dimensions.
   - A warning is thrown if the reference video is newer than the current video.
3. **Generating the Difference Video:**
   - Output highlights differences between the input videos.
   - The generator automatically computes the difference video, applying an optional mask.
   - A mask is an image with clear pixel for non-masked areas and opaque pixels for areas which should be ignored in the comparison.

# Using the Graphical User Interface (GUI)

The GUI, built with Compose multiplatform, utilizes Library 2 for interactive video difference evaluation.

1. **Application Screens:**
   - The first screen facilitates video selection, computation triggering and settings selection.
   - Settings screen allow for algorithm adjustments and mask selection.
   - After computation, a screen displays original videos side-by-side with differences highlighted.
2. **Interactive Evaluation:**
   - Users can step through videos using buttons to go frame by frame, or difference by difference.


***

For detailed instructions and additional information, refer to the respective sections in this documentation.
