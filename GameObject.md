# Overview
The GameObject class desribes some objects in the game, inherits the Entity class.
# Contructor
* `GameObject(Game game, Point pos, Vector dir)`
> Generates the game object with the coordinate system that given in `game`, position and direction.
# Methods
* `Move(Vector dir)`
> Moves the object in the direction of the vector.
* `PlanarRotate((int, int) axis, float angle)`
> Rotates an object in a plane defined by two axes by a given angle.
* `Rotate3D(float angleX, float angleY, float angleZ)`
> Rotates a 3D object by given angles.
* `SetPos(Point pos)`
> Sets the position of an object in space.
* `SetDir(Vector dir)`
> Sets the direction of an object in space.