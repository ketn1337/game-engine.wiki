# Overview
The GameCamera class dectibes a camera object in the game, inherits the GameObject class.
# Constructors
* `GameCamera(Game game, Point pos, Vector dir, float fov, float drawDistance)`
> Generates the camera object with position, direction, FoV and draw distance.
* `GameCamera(Game game, Point pos, Vector dir, float fov, float vFov, float drawDistance)`
> Generates the camera object with position, direction, FoV, vFoV and draw distance.
* `GameCamera(Game game, Point pos, float fov, Point lookAt, float drawDistance)`
> Generates the camera object with position, observed point, FoV and draw distance.
* `GameCamera(Game game, Point pos, float fov, float vFov, Point lookAt, float drawDistance)`
> Generates the camera object with position, observed point, FoV, vFoV and draw distance.