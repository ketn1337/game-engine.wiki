# Overview
The matrix class implements the matrix object, operations and different methods on matrices
# Constructors
* `Matrix(int n, int m)`
> Generates a null matrix of size (n * m).
* `Matrix(int n, int m, List<List<float>> data)`
> Generates a matrix of size (n * m) with values in data. One list in data its one row in matrix.
# Properties
* `(int, int) Size`
> Returns size of matrix (n * m).
# Methods
* `Matrix GetMatrixWithoutColumn(int num)`
> Returns new matrix without i column, i = `num`.
* `Matrix GetMatrixWithoutRow(int num)`
> Returns new matrix without i row, i = `num`.
* `double Determinant()`
> For square matrix counts a determinant.
* `Matrix Transpose()`
> Returns new transposed matrix.
* `Matrix Inverse()`
> For square matrix with non zero determinant returns new inverse matrix.
* `float BiLinearForm(Vector v1, Vector v2)`
> Returns float value of bilinear form, defined by matrix, with `v1` and `v2` as inputs.
## Static Methods