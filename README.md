# Digit Recognition with SVD and PCA (Octave)

Image compression and handwritten digit recognition in **GNU Octave**, built on linear algebra:
the **singular value decomposition (SVD)**, **principal component analysis (PCA)** and
**k-nearest neighbours**.

## Tasks

| Function | What it does |
|---|---|
| `task1.m` | **compresses an image with a truncated SVD**: keeps only the `k` largest singular values and rebuilds the image from them |
| `task2.m` | **PCA through SVD**: centres the data and takes the principal components from the SVD |
| `task3.m` | **PCA through the covariance matrix**: computes the components as the eigenvectors of the covariance matrix, sorted by eigenvalue |
| `magic_with_pca.m` | projects the training images of digits onto their first principal components |
| `classifyImage.m`, `KNN.m` | recognizes a digit: projects the new image the same way and predicts the **median label of its 5 nearest neighbours** in PCA space |

Tasks 2 and 3 compute the same components in two ways, which makes it easy to compare them.

## Helpers

- `prepare_data.m`: loads the training images and their labels.
- `prepare_photo.m`: inverts a 28×28 image and flattens it into the 784-value row used by MNIST.
- `visualise_image.m`: displays a reconstructed image.

## Run

From the `functions` folder, in Octave, call a task on an image matrix, for example:

```octave
photo = double(imread("image.png"));
compressed = task1(photo, 20);   % keep the 20 largest singular values
```
