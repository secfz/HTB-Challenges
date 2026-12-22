# Hack The Box — AI SPACE

**Category:** AI/ML  
**Difficulty:** Easy

## Challenge Description

The challenge provides a file called `distance_matrix.npy` and asks us to use the last known signal coordinates to locate the hacker. The important clues are the words *coordinates*, *space*, and *tracking algorithms*.

The supplied file is not a normal image or a list of coordinates. It is a matrix containing the distances between many points. The original points can be reconstructed from their pairwise distances using Multidimensional Scaling.

## Extracting the File

The ZIP archive is protected with the standard HTB password:

```bash
unzip -P hackthebox -o a12c733a-*.zip -d ai_space
```

The extracted file is:

```text
distance_matrix.npy
```

I identified the file type with:

```bash
file ai_space/distance_matrix.npy
```

## Inspecting the Matrix

I loaded the file with NumPy and checked its dimensions and properties:

```python
import numpy as np

data = np.load("distance_matrix.npy")

print(data.shape)
print(data.dtype)
print(data.min())
print(data.max())
print(np.allclose(data, data.T))
print(np.allclose(np.diag(data), 0))
```

The result was:

```text
(1808, 1808)
float64
0.0
7.206672551275331
True
True
```

This tells us that the file contains distances between 1808 points:

- The matrix is square, so every point has a distance to every other point.
- It is symmetric, as expected from a distance matrix.
- The diagonal is zero because every point has distance zero from itself.

## Reconstructing the Coordinates

The distance matrix can be converted back into coordinates with classical Multidimensional Scaling.

The algorithm first creates a centered Gram matrix:

```text
B = -1/2 * H * D² * H
```

where `D` is the distance matrix and `H` is the centering matrix:

```text
H = I - 1/n
```

After that, an eigendecomposition of `B` gives the coordinates. The largest eigenvalues indicate the original dimensionality of the data.

I used the following script:

```python
import numpy as np
import matplotlib

matplotlib.use("Agg")

import matplotlib.pyplot as plt


distances = np.load("distance_matrix.npy")
count = distances.shape[0]

# Build the centering matrix.
centering = np.eye(count) - np.ones((count, count)) / count

# Convert the distance matrix into a centered Gram matrix.
gram = -0.5 * centering @ (distances ** 2) @ centering

# Find the eigenvalues and eigenvectors.
eigenvalues, eigenvectors = np.linalg.eigh(gram)

# Sort from largest to smallest.
order = np.argsort(eigenvalues)[::-1]
eigenvalues = eigenvalues[order]
eigenvectors = eigenvectors[:, order]

print("Largest eigenvalues:", eigenvalues[:5])

# Keep the two significant dimensions.
coordinates = eigenvectors[:, :2] * np.sqrt(eigenvalues[:2])

# MDS can mirror one axis, so flip it for readable text.
coordinates[:, 1] *= -1

plt.figure(figsize=(20, 5))
plt.scatter(coordinates[:, 0], coordinates[:, 1], s=2, c="black")
plt.axis("equal")
plt.axis("off")
plt.savefig("flag.png", dpi=200, bbox_inches="tight")
```

The first two eigenvalues were significantly larger than the rest, showing that the points originally existed in a two-dimensional space. Plotting the reconstructed coordinates revealed text formed by the points.

## Result

The scatter plot displayed the following flag:

```text
HTB{d1st4nt_spac3}
```

## Flag

```text
HTB{d1st4nt_spac3}
```

