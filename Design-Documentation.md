The design of the software is shown in the schema below. 

The **VideoGenerator** library can be used to save sequences of images (e.g. screenshots) in a compressed way as video files. It can both be used by Android and desktop applications.
These video files can then be compared with the **DifferenceGenerator** library to find differences between similar screens and detect added or deleted images.
The graphical user interface (**GUI**) lets the user load two video files and leverages the **DifferenceGenerator** library to show matching images, their differences and deleted/added frames.

![Runtime Components](https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/62887033/a0e38b05-e216-43c3-9ad9-02367ee519ab)

For straightforward interoperability, all of these three subprojects are written in `Kotlin` and built with `Gradle`.

### **DifferenceGenerator**
The **DifferenceGenerator** library exposes the `DifferenceGenerator` class, which takes an `AlignmentAlgorithm` object, two input video file paths, an output file path and an optional mask file path.

#### Masking

A mask is an image that is applied to another image to mask out parts of the image that are deemed irrelevant for generating the differences between two images. Currently, the only way of applying a mask is by supplying the `DifferenceGenerator` a file path to a mask image file, which contains opaque pixels where content should be masked, while transparent pixels depict areas that are intended to be checked for differences.

#### Alignment

There are mutliple assumptions about the input videos:
- Images occur without immediate repitition
- Images stay in the same order if they are included in both videos
- The similarity of two images can be computed by looking at the amount of differing pixels
- It is expected that images are added and removed between two videos
- Many frames will be exactly the same in both videos

These assumptions made us choose to work with sequence alignment algorithms, which are dynamic programming approaches using similarity metrics to calculate an optimal path through both sequences including matches, insertions and deletions.

For these algorithms, there is an interface `AlignmentAlgorithm` which is at the time by two different approaches.

##### `Gotoh` algorithm

An algorithm used for global (whole sequences) alignments, which reduces penalty for longer insertions and deletions depending on the used hyperparameters.

##### Divide and Conquer approach

The `DivideAndConquerAligner` takes a `VideoFrameHasher` and an `AlignmentAlgorithm` instance. Due to the 5th assumption about the videos (above), there are a lot of expected exact matches between the two image sequences. These matching pairs can be used to generate anchor points in the alignment, effectively reducing the running time of usually *quadratic* nature to optimally *linear*. For that the hashes of all images in the sequences are compared to find all exact pairs. If a mask is given, it is applied during the hashing (using the `MaskedImageGrabber`).

The `AlignmentAlgorithm` (e.g. `Gotoh`) passed as argument to the D&C class is used to compute alignments between matches.

#### Output

After computing the alignment sequence, an output video can be generated which contains an image for every alignment element with the following color coding:
- Match: *Black* pixels for matching pixels, *red* for differing pixels
- Insertion: All pixels of the image are *green*
- Deletion: All pixels of the image are *blue*

This video can further be used by other programs.

Alternatively, the **GUI** can access the alignment produced by the **DifferenceGenerator** directly and display the differences accordingly.