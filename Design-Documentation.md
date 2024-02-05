# Runtime Components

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

# DifferenceGenerator Library

This library focuses on comparing two sequences of images to identify inserted, deleted, or edited images. A modified version of the Gotoh algorithm, a sequence alignment algorithm popular in bioinformatics, is utilized. Dynamic programming is employed to find a good alignment (though not optimal in this case). To speed up the process, a divide and conquer approach is implemented that splits the problem at every perfectly matching frame.

The DifferenceGenerator library exposes the `DifferenceGenerator` class, taking an `AlignmentAlgorithm` object, two input video file paths, an output file path, and an optional mask file path.

![296846385-948f60d5-4ed1-4d86-a366-e3307b02afb3](https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/96189996/62847773-71bd-4124-af65-5e4dc4576877)



## Assumptions

Assumptions about input videos:
- Images can occur multiple times.
- Images stay in the same order if included in both videos.
- Similarity of two images computed by differing pixels.
- An image can be added/deleted.
- Many frames will be exactly the same in both videos.

## Alignment Elements

- Match - Two images are equal
- Edit - An image in the new sequence was edited
- Insertion - A new image was added to the new sequence
- Deletion - An image from the reference sequence was deleted

## Alignment

The result of the comparison is an alignment. This does not contain the original images but only the information about how these sequences are best aligned to each other. 

This alignment can be expressed as a sequence of the terms defined above (e.g., Match, Match, Deletion, Match, Edit, Match, Insertion, Match).

The alignment can also be expressed as an image sequence of black(match), red(deletion), green(insertion), and black/yellow(edit) frames (see Visual Encoding in picture above).

## Calculating the Alignment

Info: The problem faced here is similar to sequence alignment problems common in Bioinformatics. Thus, many bioinformatics algorithms are capable of solving these kinds of issues. The easiest of this is the **Needleman-Wunsch** algorithm (NW).

![297108168-e355290a-850c-4326-a18e-8389d9efa5e0](https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/96189996/4f3bbda8-b2f7-41a6-bd14-ebc77d8178f0)


### Needleman-Wunsch Algorithm

Even though the **Gotoh algorithm** is used in this project as a sequence alignment algorithm, the NW algorithm will be explained first using an example(Picture above). NW is a dynamic programming algorithm on a 2D matrix, each sequence on one axis. The algorithm calculates a score for every possible pair and for every element being an insertion or deletion. 

For the calculation, a `gap penalty` is set and applied when introducing a gap into the alignment. Additionally, a `mismatch penalty` is subtracted when the algorithm matches two values that are not equal. 

In normal bioinformatic sequence alignment, two elements or characters can either be equal or not. Thus, in the vanilla NW algorithm, there is a `match score` and a `mismatch score`.

For the application on images, this is different. A **Metric** is introduced that measures how similar two images are. One possible metric is the `Pixel Count Metric` (Count pixel differences between the images). In this case, the metric is used as a continuous function instead of the two discrete values match/mismatch. 

<img src="https://github.com/amosproj/amos2023ws03-gui-frame-diff/assets/59832939/946d7225-339e-42ff-a110-1bc36afeb7b7" width="400">

Starting from the upper left cell of the matrix, for every cell, three options are considered and their maximum is taken.
 
- **Match:** take the value from the diagonal (left, upper) cell and subtract the `metric`
- **Deletion:** take the value from the left cell and subtract the `gap penalty`
- **Insertion**: take the value from above and subtract the `gap penalty`

**info:** If the alignment moves vertically or horizontally, a gap (insertion or deletion) is introduced because the alignment only proceeds with one sequence (on one axis). If it moves diagonally, it proceeds on both axis, thus the sequences are matched.

Upon arriving in the bottom right cell, the actual alignment needs to be **traced back**.
This is done by starting from the bottom right cell and always going in the direction of the maximum value of the three preceding cells.

### Gotoh Algorithm

The Gotoh algorithm builds upon the NW and adds the possibility to account for the gap length. Meaning that a sequence of `n` Insertions or Deletions can be punished less (or more) than just `n * gap_score`. In our case this makes particular sense because it is likely that multiple frames are added at the same time. There are now a `gap open score` and a `gap extension score`. But for this, it needs 3 matrices instead of 1.

The algorithm uses three matrices: **score**, **gapA**, and **gapB**. These matrices are used to keep track of the scores for matching images, opening a gap in sequence A, and opening a gap in sequence B, respectively ([More information and interactive example](https://rna.informatik.uni-freiburg.de/Teaching/index.jsp?toolName=Gotoh)).

### Divide and Conquer

A divide and conquer approach is added to the algorithm to speed up calculation and improve accuracy(see picture above). This involves finding perfect matching frames first and using them to exclude large fractions of the matrix from calculation. This is possible because, if there is a perfect match, the alignment has to pass this cell. Thus, everything to the upper right and lower left of the cell can be excluded.

Each image is hashed to be able to find identical images fast without using a pixel-wise comparison.
We ignore frames if they appear multiple times in a video, since then it it unknown with identical match is correct.

## Masking

A mask is an image applied to a frame to mask out parts deemed irrelevant for generating differences. We use opaque pixels for areas that are to be ignored and clear pixels for areas that are taken into account.

## Output

After computing the alignment sequence, an output video is generated with color coding:
- **Match:** Black pixels for matching, red for differing.
- **Insertion:** All pixels are green.
- **Deletion:** All pixels are blue.
- **Perfect Match:** All pixels are black.

The GUI can also access the alignment produced by the DifferenceGenerator directly.

# GUI

