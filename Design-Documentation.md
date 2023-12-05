The design of the software is shown in the schema below. 

The *VideoGenerator* library can be used to save sequences of images (e.g. screenshots) in a compressed way as video files. It can both be used by Android and desktop applications.
These video files can then be compared with the *DifferenceGenerator* library to find differences between similar screens and detect added or deleted images.
The graphical user interface (*GUI*) lets the user load two video files and leverages the *DifferenceGenerator* library to show matching images, their differences and deleted/added frames.

![Runtime Components](https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/62887033/a0e38b05-e216-43c3-9ad9-02367ee519ab)

For straightforward interoperability, all of these three subprojects are written in `Kotlin` and built with `Gradle`.

The `DifferenceGenerator` library exposes the `DifferenceGenerator` class, which takes an `AlignmentAlgorithm` object and two video file paths.