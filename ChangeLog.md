# lab2
## Rework lab1
* Tests done for classes Matrix, Vector, Point, VectorSpace and CoordinateSystem.
* Method `float ScalarProduct(Vector v)` realized by using method `float BilinearForm(Vector v1, Vector v2)`.
* Added exceptions: for constructor in class Matrix, for reference by index in class Matrix, for constructor in class VectorSpace, for method `ScalarProduct` and `AsVector` in class VectorSpace.
* Added new private field in class VectorSpace - `_dimOfVectors`. It is using for same dimensions of vectors.
* Added new properties in class CoordinateSystem:
- `InitialPt` - returns initial point.
- `Basis` - returns basis.
* Method `AsVector` in class VectorSpace now returns Vector object.
## lab2
* Inheritance `Vector : Matrix` and `Point : Vector` removed.
* Added private fields in class Vector - `_dim`, `_data`.
* Added two constructors for class Vector.
* Added method `AsMatrix` in class Vector.
* Added method `TransposeAsMatrix` in class Vector.
* Added operators `vector + vector`, `vector - vector`, `vector * scalar`, `scalar * vector`, `vector / scalar`.
* Added methods `GetRotationMatrix`, `GetRotationMatrix_X`, `GetRotationMatrix_Y`, `GetRotationMatrix_Z`, `Rotate` in class Matrix.
* Added private fields in class Point - `_dim`, `_data`.
* Added two constructors for class Point.
* Added reference by index in class VectorSpace.
* Written documentation for classes Matrix, Vector, Point, VectorSpace and CoordinateSystem.