# Handwritten Digit Recognition with KNN

A Java project for recognizing handwritten digits from the MNIST dataset using **K-nearest neighbors (KNN)**. It also includes experiments with **K-means clustering**, image preprocessing, and a Swing viewer for inspecting images and predictions.

The algorithms are implemented directly in Java, making the project useful for exploring how distance-based classification and clustering work.

## Features

- KNN classification using Euclidean distance and majority voting.
- K-means clustering with configurable cluster counts and stopping criteria.
- Image preprocessing: speckle removal, thresholding, and downsizing.
- An experimental deskewing implementation.
- An MNIST IDX file reader and image viewer.
- Synthetic image generation for exploring clustering behavior.

## Requirements

- **JDK 17 or newer** to compile all source files.
- A graphical desktop environment when using the Swing viewer.

No third-party Java libraries are required. The repository includes the MNIST training and test files in `src/`.

## Quick start

Clone the repository and run the following commands from its root directory:

```bash
git clone https://github.com/imxgine/KNN.git
cd KNN
mkdir -p out
javac -d out src/*.java
java -cp out KNNClassifier
```

This entry point loads the training and test data, uses the original training labels, and runs KNN without clustering by default.

**The current evaluation checks only the first 100 test images**, using `k = 10`. It prints misclassified examples and an accuracy summary. This is a small development check, not a full MNIST benchmark.

To choose a different number of neighbors:

```bash
java -cp out KNNClassifier -k 3
```

Keep the working directory at the repository root: dataset paths are relative to `src/`.

## How it works

### K-nearest neighbors

KNN stores the training images and their labels. For each test image, it:

1. Calculates the Euclidean distance to every training image using pixel intensities.
2. Sorts the training examples by distance.
3. Selects the nearest `k` examples.
4. Predicts the digit with the most votes.

In the current implementation, tied votes favor the lowest digit among the tied classes. Each prediction scans the full training set and sorts all distances, so evaluating many test images can be computationally expensive.

### K-means clustering

K-means groups images by repeatedly assigning them to the nearest cluster mean and recalculating those means. Clustering stops when sufficiently few assignments change or an iteration limit is reached.

Cluster indices are not digit labels. The project explores assigning digit labels to clusters and then using the relabeled images for KNN. `Main.java` assigns each cluster its most common original training label; the optional clustering path in `KNNClassifier.java` uses a hard-coded label mapping.

These are experimental paths. Their accuracy should be compared with KNN using the original training labels.

### Image preprocessing

`Image.customizeImage(...)` applies the following operations:

| Step | Operation | Purpose |
| --- | --- | --- |
| 1 | Remove connected nonzero components smaller than 8 pixels | Remove small speckles |
| 2 | Threshold pixel intensities at 128 | Convert the image to black and white |
| 3 | Average each 2×2 pixel block | Reduce a 28×28 image to 14×14 |

Downsizing reduces the number of pixels from **784 to 196**, giving distance calculations four times fewer pixel comparisons. This does not necessarily mean a fourfold improvement in total runtime, because sorting and other work remain.

Since averaging happens after thresholding, the smaller image can contain gray values representing partial stroke coverage within a block. Downsizing may reduce sensitivity to small variations, but it can also remove details that help distinguish digits.

**Training and test images must use the same preprocessing.**

## Entry points and options

### `KNNClassifier`

The quick-start entry point for classification and a small accuracy check.

| Option | Default | Description |
| --- | --- | --- |
| `-k <number>` | `10` | Number of KNN neighbors; also controls cluster count when clustering is enabled |
| `-cluster` | Disabled | Enable the experimental clustering path |
| `-iteration <number>` | `100` | Iteration limit passed to clustering |

The argument parser accepts values from 1 to 255 for `-k` and `-iteration`. However, the clustering path contains a fixed mapping of 10 cluster labels and is not generally compatible with arbitrary cluster counts. Review that mapping before using `-cluster`.

### `Main`

Combines preprocessing, clustering, cluster labeling, KNN prediction, and optional visualization.

**This path currently needs a preprocessing fix before use:** it resizes training images but leaves test images at their original dimensions. In `Main.java`, apply preprocessing to both arrays before classification:

```java
Image.customizeImage(images);
Image.customizeImage(testImages);
```

Without this change, prediction attempts to compare 28×28 test images against 14×14 training images and can throw an array-bounds exception.

After applying the fix, an example command is:

```bash
java -cp out Main -km 10 -kn 3 -i 100 -s 0
```

Recompile after editing the source. The example disables visualization with `-s 0`.

| Option | Default | Description |
| --- | --- | --- |
| `-km <number>` | `10` | Number of clusters |
| `-kn <number>` | `3` | Number of KNN neighbors |
| `-i <number>` | `0` | Clustering iteration limit; `0` uses the convergence criterion without a fixed limit |
| `-tol <number>` | `-1` | Maximum changed assignments allowed for convergence; `-1` uses training-set size divided by 1,000 |
| `-s <number>` | `10` | Viewer scale; `0` disables the viewer |
| `-f <path>` | `src/train-images.idx3-ubyte` | Training images |
| `-l <path>` | `src/train-labels.idx1-ubyte` | Training labels |
| `-test <path>` | `src/t10k-images.idx3-ubyte` | Test images |
| `-tlabels <path>` | `src/t10k-labels.idx1-ubyte` | Test labels |

## Project structure

| File | Responsibility |
| --- | --- |
| `src/KNNClassifier.java` | KNN implementation and standalone evaluation |
| `src/Clusterer.java` | K-means implementation and cluster analysis |
| `src/Main.java` | Combined preprocessing, clustering, and classification flow |
| `src/Image.java` | Pixel data, distances, and image transformations |
| `src/Reader.java` | Reading MNIST image and label files |
| `src/Viewer.java`, `src/Gui.java` | Image visualization |
| `src/Canvas.java`, `src/CanvasPanel.java`, `src/BoundingBox.java` | Canvas and display helpers |
| `src/ImageTest.java` | Manual image-processing experiment |
| `src/TestSet.java` | Synthetic image generation |

`ImageTest` is a manual visual experiment, not an automated assertion-based test suite.

## Evaluation and current limitations

To evaluate the entire test set through `KNNClassifier`, change:

```java
int testLimit = 100;
```

to:

```java
int testLimit = testData.length;
```

Then recompile and rerun. The program currently reports accuracy using this limit. Record the entry point, neighbor count, preprocessing settings, clustering settings, test-set size, and runtime when comparing experiments.

Other areas for improvement:

- Handle empty clusters before calculating their means; currently they can cause division by zero.
- Separate the number of digit classes from the number of clusters. Some cluster-label counting arrays currently use the cluster count as their size.
- Validate neighbor counts, image dimensions, dataset headers, and command-line arguments consistently.
- Keep original labels separate from cluster assignments and predictions, which currently mutate image labels.
- Replace full distance sorting with a bounded collection of the nearest `k` candidates.
- Add automated correctness checks and reproducible accuracy and runtime measurements.

Deskewing remains experimental and is disabled in the default `customizeImage` pipeline. No benchmark accuracy or measured speedup is claimed here.
