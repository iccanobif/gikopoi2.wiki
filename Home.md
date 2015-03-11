TODO:

- Make the character movements smooth interpolating with tween.js (or something equivalent)
- Make the chat features actually usable:
    - Move the message log to the bottom?
    - Add scrollbars
- Add a user count at the top right (gikopoi style)
- Make the only room we have now look less ugly
- Make decent 3d models for the avatars
- Make a convenient way to model several rooms. For example:
    - Make a Room class with virtual methods like 
        - checkCollision(x, z) (returning a boolean) -> to check if the camera can move at that particular point and avoid passing through walls and forniture
        - drawToScene(scene)
        - removeFromScene(scene) -> before changing room?
    - Make various subclasses of Room that implement a specific room

TODO (further in the future):
- Look into WebRTC for audio and video streaming
- Model a lot of rooms
