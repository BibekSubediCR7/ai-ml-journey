# Linear Algebra

Linear algebra is the language ML uses for data. Every dataset is a matrix, every row is a vector, and most algorithms are matrix operations underneath.

## Why it matters for ML

1. **Data representation:** tables, text embeddings, images and video all become vectors, matrices or tensors.
2. **Higher dimensions:** ideas we can picture in 2D or 3D, such as distance, angle and a dividing line, generalise to thousands of dimensions. A line in 2D becomes a **hyperplane** in n-D.
3. **Speed:** GPUs are built for exactly these operations.

## Building blocks

| Object | What it is | Example |
|--------|------------|---------|
| **Scalar** | A single number | `5` |
| **Vector** | An ordered list of numbers: a point or direction | `[2, -3, 1]` |
| **Matrix** | A 2D grid of numbers, e.g. a dataset | rows = samples, columns = features |
| **Tensor** | The n-dimensional generalisation | an RGB image is height × width × 3 |

## Key vector operations

| Operation | Formula | Use in ML |
|-----------|---------|-----------|
| **Magnitude (L2 norm)** | $\lVert a \rVert = \sqrt{\sum a_i^2}$ | Size of a vector |
| **Euclidean distance** | $\lVert a - b \rVert$ | k-Nearest Neighbours, clustering |
| **Dot product** | $a \cdot b = \sum a_i b_i$ | The core of linear models and neural networks |
| **Cosine similarity** | $\frac{a \cdot b}{\lVert a \rVert \lVert b \rVert}$ | Similarity between text embeddings and documents |
| **Projection of a onto b** | $\frac{a \cdot b}{b \cdot b}\, b$ | Dimensionality reduction (PCA) |
| **Mean centering** | $x - \bar{x}$ | A preprocessing step before PCA and scaling |

**Dot product properties shown in the notebook:**
- commutative: $A \cdot B = B \cdot A = 32$
- distributive: $A \cdot (B + C) = A \cdot B + A \cdot C = 82$

**Cosine similarity reads as direction, not size:**
- vectors pointing opposite ways score close to −1 (−0.97 in the notebook)
- vectors pointing in similar directions score close to +1 (0.93)

## A hyperplane in practice

The equation $3x - 2y + z = 1$ is a plane in 3D. Points such as $(0, 0, 1)$ and $(2, 5, -3)$ lie on it. Linear classifiers separate classes with exactly this kind of surface.

## Interview questions

1. What is the geometric meaning of the dot product?
2. When would you use cosine similarity instead of Euclidean distance?
3. What is a hyperplane, and where does it appear in ML?
4. Why do we mean-centre data before PCA?
5. Why does k-NN need feature scaling? (Hint: Euclidean distance.)

## Files

| # | File | Open |
|---|------|------|
| 01 | Linear Algebra notes, part 1: scalars, vectors, matrices, tensors | [PDF](01_Linear_Algebra_Notes_Part1.pdf) |
| 02 | Linear Algebra notes, part 2 | [PDF](02_Linear_Algebra_Notes_Part2.pdf) |
| 03 | Linear Algebra notes, part 3 | [PDF](03_Linear_Algebra_Notes_Part3.pdf) |
| 04 | Vectors: norms, distances, dot product, cosine similarity, mean centering | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Mathematics%20for%20ML/01_Linear_Algebra/04_Vectors.ipynb) |
| 05 | Vector tasks: 10 solved problems | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Mathematics%20for%20ML/01_Linear_Algebra/05_Vectors_Tasks.ipynb) |
