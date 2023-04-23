# Overview
The Vector class implements the vector object, operations and different methods on vectors.
# Constructors
* `Vector(int dimension)`
> Generates a null vector with the dimension = `dim`.
* `Vector(float[] values)`
> Generates a vector with given values and with the dimension = `values.Length`.
# Properties
* `int Count`
> Returns the dimension of a vector.
# Methods
## Non-static methods
* `float ScalarProduct(Vector v)`
> For the same dimensions of vectors returns scalar product of vectors `this` and `v`.
* `Vector VectorProduct(Vector v)`
> For `this.Count = 3 && v.Count = 3` returns vector product of vectors `this` and `v`.
* `float Length()`
> Returns the length of a vector.
* `Matrix AsMatrix()`
> Returns a vector as a matrix.
* `Matrix TransposeAsMatrix()`
> Returns `this.AsMatrix.Transpose`.
## Override methods
* `string ToString()`
> a