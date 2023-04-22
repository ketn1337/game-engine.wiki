# Overview
The matrix class implements the matrix object, operations and different methods on matrices
# Constructors
* `Matrix(int n, int m)`
> Generates a null matrix of size (n * m).
* `Matrix(int n, int m, List<List<float>> data)`
> Generates a matrix of size (n * m) with values in data. One list in data its one row in matrix.
# Properties
* `(int, int) Size`
> Return size of matrix (n * m).
# Methods
* `Matrix GetMatrixWithoutColumn(int num)`
> Return new matrix without i column, i = num.
* `Matrix GetMatrixWithoutRow(int num)`
> Return new matrix without i row, i = num.