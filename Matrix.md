# Overview
The matrix class implements the matrix object, operations and different methods on matrices
# Constructors
* `Matrix(int n, int m)`
> Generates a null matrix with `Size = (n, m)`.
* `Matrix(int n, int m, List<List<float>> data)`
> Generates a matrix with `Size = (n, m)` with values in data. One list in data its one row in matrix.
# Properties
* `(int, int) Size`
> Returns size of matrix [n ⨯ m].
# Methods
## Non-static Methods
* `Matrix GetMatrixWithoutColumn(int num)`
> For `num < _m && num >= 0` returns new matrix without i column, i = `num`.
* `Matrix GetMatrixWithoutRow(int num)`
> For `num < _n && num >= 0` returns new matrix without i row, i = `num`.
* `double Determinant()`
> For square matrix counts a determinant.
* `Matrix Transpose()`
> Returns new transposed matrix.
* `Matrix Inverse()`
> For square matrix with non-zero determinant returns new inverse matrix.
* `float BiLinearForm(Vector v1, Vector v2)`
> Returns float value of bilinear form, defined by matrix, with `v1` and `v2` as inputs.
## Static Methods
* `Matrix GetRotationMatrix(int dim, int[] axes, float angle)`
> For `axes[0] < dim && axes[1] < dim` returns rotation matrix with dimension = `dim` to a given angle.
* `Matrix GetRotationMatrix_X(float angle)`
> Returns rotation matrix in 3d around the X-axis to a given angle.
* `Matrix GetRotationMatrix_Y(float angle)`
> Returns rotation matrix in 3d around the Y-axis to a given angle.
* `Matrix GetRotationMatrix_Z(float angle)`
> Returns rotation matrix in 3d around the Z-axis to a given angle.
* `Matrix Rotate(float x, float y, float z)`
> Returns rotation matrix on angles `x`, `y`, `z` in 3d.
* `Matrix Identity(int n)`
> Returns identity matrix with `Size = (n, n)`.
* `Matrix Gram(params Vector[] args)`
> Returns Gram matrix with `Size = (args.Length, args.Length)`.
## Override Methods
* `string ToString()`
> Convert matrix to string.
# Operators
* `matrix[int i, int j]`
> For `(i >= 0 && i < _n) && (j >= 0 && j < _m)` returns i and j element of matrix and replaces i and j element with a given value, type of value is float.
* `matrix[int i]`
> For `(i >= 0 && i < _n)` returns i row of matrix as matrix and replaces i row of matrix with a given value, type of value is Matrix.