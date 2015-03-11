TODO:

- Make a convenient way to model several rooms. For example:
    - Make a Room class with virtual methods like 
        - checkCollision(x, z) (returning a boolean) -> to check if the camera can move at that particular point and avoid passing through walls and forniture
        - drawToScene(scene)
        - removeFromScene(scene) -> before changing room?
    - Make various subclasses of Room that implement a specific room
- 