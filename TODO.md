## Client:
- Mobile phones disconnect the websocket when the screen goes dark, and as soon as they reconnect, the server will send the full user list but the client won't clean up the existing users.. fix that

 ## OLD TODOs
### They're mostly useless, as now we'll be using maf's front-end instead of three.js
- Make the character movements smooth interpolating with tween.js (or something equivalent)
- Make the chat features actually usable:
    - Move the message log to the bottom?
    - Add scrollbars
- Add a user count at the top right (gikopoi style)
- Now, when a user is moving, his new position is sent to the server once every 10 frames. it might be good to send an update when the movement stops, too, to avoid going out of sync.
- Make the only room we have now look less ugly
- Make decent 3d models for the avatars
- Add an 3rd person (isometric?) camera and make it possible to switch between 1st person and 3rd person
- Make a convenient way to model several rooms. For example:
    - Make a Room class with abstract methods like 
        - checkCollision(x, z) (returning a boolean) -> to check if the camera can move at that particular point and avoid passing through walls and forniture
        - drawToScene(scene)
        - removeFromScene(scene) -> before changing room?
    - Make various subclasses of Room that implement a specific room
    - Alternatively, come up with an XML(?) map format?
        - for each square, define for each side, if there's a wall, its height and texture
        - or just make a list of the objects in the room (either cubes or .obj models), plus a list of "walkable" areas, defined as squares...

TODO (further in the future):
- Look into WebRTC for audio and video streaming
- Model a lot of rooms
