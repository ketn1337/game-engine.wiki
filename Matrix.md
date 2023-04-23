# Overview
The matrix class implements the matrix object, operations and different methods on matrices
# Constructors
* `Matrix(int rows, int columns)`
> Generates a null matrix with `Size = (rows, columns)`.
* `Matrix(int rows, int columns, List<List<float>> data)`
> Generates a matrix with `Size = (rows, columns)` with values in data. One list in data its one row in matrix.
# Properties
* `(int, int) Size`
> Returns size of matrix [`rows` ⨯ `columns`].
# Methods
## Non-static Methods
* `Matrix GetMatrixWithoutColumn(int num)`
> For `num < columns && num >= 0` returns new matrix without i column, i = `num`.
* `Matrix GetMatrixWithoutRow(int num)`
> For `num < rows && num >= 0` returns new matrix without i row, i = `num`.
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
* `matrix1 + matrix2`
> For same matrices returns their sum.
* `matrix1 - matrix2`
> For same matrices returns their difference.
* `matrix1 * matrix2`
> For `matrix1._columns = matrix2._rows` returns their multiplication.
* `matrix * scalar` or `scalar * matrix`
> Returns a matrix multiplied by a scalar.
* `matrix / scalar`
> Returns a matrix multiplied by (1 / scalar).
* `matrix1 / matrix2`
> Returns m1 * m2.Inverse().