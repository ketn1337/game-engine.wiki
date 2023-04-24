# Overview
The vector space class describes a non-empty set of vectors, with the operations of multiplication and addition introduced on them, as well as some axioms.
# Contructors
* `VectorSpace(List<Vector> data)`
> Generates the vector space with the vectors that given in `data`.
# Methods
* `float ScalarProduct(Vector vector1, Vector vector2)`
> Returns a scalar product of the vector1 and vector2. Count by using the Gram matrix. Can calculate the scalar product in an oblique coordinate system.
* `Vector AsVector(Point point)`
> Returns the point as the vector.