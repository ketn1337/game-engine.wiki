# Overview
The Point class implements the point object, operations and different methods on points.
# Constructors
* `Point(int dim)`
> Generates the null point with the dimension = `dim`.
* `Point(float[] values)`
> Generates the point with given values and with the dimension = `dim`.
# Properties
* `int Count`
> Returns the dimension of the point.
# Methods
## Override Methods
* `string ToString()`
> Convert the point to string.
# Operators
* `point[int i]`
> For `i >= 0 && i < dim` returns i element of the point and replaces i element of the point with a given value.
* `point + vector`
> For the same dimensions of the vector and the point returns new point, obtained by adding the coordinates of the vector and the point.
* `point - vector`
> Returns `point + (-1) * vector`.