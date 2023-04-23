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
> Convert vector to string.
# Operators
* `vector[int i]`
> For `i >= 0 && i < _dim` returns i element of a vector and replace i element with a given value.
* `vector1 % vector2`
> Returns `v1.ScalarProduct(v2)`.
* `vector1 ^ vector2`
> Returns `v1.VectorProduct(v2)`.
* `vector1 + vector2`
> For the same dimensions of vectors returns their sum.
* `vector1 - vector2`
> For the same dimensions of vectors returns their difference.
* `vector * scalar` or `scalar * vector`
> Returns a vector multiplied by a scalar.
* `vector / scalar`
> For `scalar != 0` returns a vector multiplied by (1 / scalar).