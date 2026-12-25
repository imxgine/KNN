# Handwritten Digit Recognition

A Java implementation of **K-nearest neighbors (KNN)** for recognizing handwritten digits from the MNIST dataset. Includes K-means clustering experiments, image preprocessing, and a Swing image viewer.

## Run

Requires **JDK 17+**. The dataset is included in `src/`.

```bash
git clone https://github.com/imxgine/KNN.git
cd KNN
mkdir -p out
javac -d out src/*.java
java -cp out KNNClassifier
```

Run commands from the repository root. To change the number of neighbors, use `KNNClassifier -k 3` in the last command.

## How it works

KNN compares an image with the training images using pixel-based Euclidean distance, then predicts the most common digit among its nearest neighbors.

The optional preprocessing pipeline removes speckles, thresholds pixels, and downsizes images from 28×28 to 14×14. This gives distance calculations four times fewer pixels to compare. Training and test images must receive the same preprocessing.

## Accuracy

A verified run of the default classifier achieved **96% accuracy (96/100)** using:

- 60,000 MNIST training images.
- The first 100 test images.
- `k = 10`, without clustering or preprocessing.

This is a small-sample result, not accuracy on the full 10,000-image test set. To evaluate the full set, change `testLimit` in `KNNClassifier.java` to `testData.length` and recompile.

## Notes

- Use `KNNClassifier` for the basic classification demo.
- `Main.java` combines preprocessing and clustering, but currently preprocesses only the training images. Apply `Image.customizeImage(testImages)` as well before using that path.
- Clustering and deskewing are experimental; clustering still needs empty-cluster handling.
