# Determinant
## Definition
## Interpretation
Let $\mathbf{A}$ be a square matrix (representing a linear map).

Take the unit cube $[0, 1]^n$ and apply the linear map (matrix).

- The signed volume of the resulting parallelogram is equal to $\operatorname{det}(\mathbf{A})$.
- The sign of the determinant is negative if the linear map flips orientation.

### Determinant of Zero
$
\operatorname{det}(\mathbf{A}) = 0
$ if and only if the matrix is non-invertible

- $\Rightarrow$
    - Determinant of zero geometrically means that the volume collapses.
    - We can think of this as the output as having a lower dimension than the input space.
    - This implies that some inputs will have to be mapped to the same output.
    - This implies the matrix is non-invertible
- $\Leftarrow$
    - If the matrix is non-invertible, its null-space has dimension greater than 0.
    - This implies by rank-nullity that the dimensionality of the parallelogram is less than the dimensionality of the input space.
    - This implies that the parallelogram has 0 volume, and thus determinant of 0.


### Determinant of Identity
$$
\operatorname{det}(\mathbf{I}) = 1
$$
Since the identity matrix leaves the volume unchanged.

### Determinant of Product
$$
\operatorname{det}(\mathbf{A} \mathbf{B}) = \operatorname{det}(\mathbf{A})\operatorname{det}(\mathbf{B})
$$
Since when we apply two linear transformations, each one of them multiplies the volume by the determinant of its matrix.

### Determinant of Scalar Multiple of Matrix
$$
\operatorname{det}(c \mathbf{A}) = c^n \operatorname{det}(\mathbf{A})
$$
Since we are scaling all axes of the parallelogram, which multiples the volume by $c^n$.

### Determinant equals product of eigenvalues
$$
\operatorname{det}(\mathbf{A}) = \prod \lambda_i
$$
You can think of applying the matrix as rotating the input hypercube into the eigenbasis, then stretching the result along each eigenvector by its corresponding eigenvalue.

Along each eigenvector direction, the matrix is stretched by the corresponding eigenvalue. The total scaling factor for the volume is the product of the eigenvalues.

Last Reviewed: 12/30/26
