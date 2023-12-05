[# Software Design Documentation

## Runtime Components

The software is comprised of three main components:

- **VideoGenerator Library:**
  - Saves sequences of images as compressed video files.
  - Usable by both Android and desktop applications.

- **DifferenceGenerator Library:**
  - Compares video files to find differences between frames.
  - Utilizes an AlignmentAlgorithm for sequence alignment.
  - Supports masking to exclude irrelevant content.

- **Graphical User Interface (GUI):**
  - Allows users to load two video files.
  - Uses the DifferenceGenerator library to display matching images, differences, and added/deleted frames.

![Runtime Components](https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/62887033/a0e38b05-e216-43c3-9ad9-02367ee519ab)

For interoperability, all subprojects are written in `Kotlin` and built with `Gradle`.

### DifferenceGenerator Library

The DifferenceGenerator library exposes the `DifferenceGenerator` class, taking an `AlignmentAlgorithm` object, two input video file paths, an output file path, and an optional mask file path.

#### Masking

A mask is an image applied to a frame to mask out parts deemed irrelevant for generating differences.

#### Alignment

Assumptions about input videos:
- Images can occur multiple times.
- Images stay in the same order if included in both videos.
- Similarity of two images computed by differing pixels.
- An image can be added/deleted.
- Many frames will be exactly the same in both videos.

Sequence alignment algorithms, extending the `AlignmentAlgorithm` interface, are used. Two approaches:
- **Gotoh Algorithm:** Global alignments, penalizing longer insertions/deletions less.
- **Divide and Conquer Approach:** Linear time complexity, leveraging exact matches as anchors.

#### Output

After computing the alignment sequence, an output video is generated with color coding:
- **Match:** Black pixels for matching, red for differing.
- **Insertion:** All pixels are green.
- **Deletion:** All pixels are blue.

The GUI can also access the alignment produced by the DifferenceGenerator dire


The design of the software is shown in the schema below. 

The **VideoGenerator** library can be used to save sequences of images (e.g. screenshots) in a compressed way as video files. It can both be used by Android and desktop applications.
These video files can then be compared with the **DifferenceGenerator** library to find differences between similar frames and detect added or deleted images.
The graphical user interface (**GUI**) lets the user load two video files and leverages the **DifferenceGenerator** library to show matching images, their differences and deleted/added frames.

![Runtime Components](https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/62887033/a0e38b05-e216-43c3-9ad9-02367ee519ab)

For straightforward interoperability, all of these three subprojects are written in `Kotlin` and built with `Gradle`.

### **DifferenceGenerator**
The **DifferenceGenerator** library exposes the `DifferenceGenerator` class, which takes an `AlignmentAlgorithm` object, two input video file paths, an output file path and an optional mask file path.

#### Masking

A mask is an image that is applied to a frame to mask out parts of it that are deemed irrelevant for generating differences between two images. Currently, the only way of applying a mask is by supplying the `DifferenceGenerator` a file path to a mask image file. This file contains solid pixels where content should be masked and transparent pixels where content should be differentiated.

#### Alignment

There are multiple assumptions about the input videos:
- Images can occur multiple times in a video
- Images stay in the same order if they are included in both videos
- The similarity of two images can be computed by looking at the amount of differing pixels
- An Image can be added/deleted from a video
- Many frames will be exactly the same in both videos

These assumptions made us choose to work with sequence alignment algorithms. The algorithms use a dynamic programming approach with a similarity metric to calculate an optimal path through both sequences including matches, insertions, and deletions.

These algorithms extend the `AlignmentAlgorithm` interface.  There are currently two approaches.

##### `Gotoh` algorithm

An algorithm used for global (whole sequences) alignments, which penalizes longer insertions and deletions less than creating new ones. The penalties are dependent on hyperparameters.

##### Divide and Conquer approach

The `DivideAndConquerAligner` takes a `VideoFrameHasher` and an `AlignmentAlgorithm` instance. Based on the 5th assumption (above), there are a lot of expected exact matches between the two image sequences. Since single exact matches are assumed to occur at the same time in both videos, we can use them as anchors. This effectively reduces the running time of the usually *quadratic* nature to an optimally *linear* one. To achieve this, hashed frames are compared to find all exact pairs. If a mask is given, it is applied during hashing (using the `MaskedImageGrabber`).

The `AlignmentAlgorithm` (e.g. `Gotoh`) is passed as an argument to the `D&C` class and further used to compute alignments in-between matches.

#### Output

After computing the alignment sequence, an output video is generated. It contains an image for every alignment element with the following color coding:
- Match: *Black* pixels for matching pixels, *red* for differing pixels
- Insertion: All pixels of the image are *green*
- Deletion: All pixels of the image are *blue*

This video can further be used by other programs.

Alternatively, the **GUI** can access the alignment produced by the **DifferenceGenerator** directly and display the differences accordingly.