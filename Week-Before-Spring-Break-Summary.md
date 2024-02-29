## Prefabs:
They are located in Assets/Josh Berger
### Barricade
* 4 walls holding the user, specifically for the Range scene.
* Their heights are 0.85 so the user is able to shoot over them.
* They have a Box Collider and have the BarricadePart tag, so the camera will experience collisions with it (more on that later).

### FriendlyOnPole
* Holds the Friendly GameObject on a Pole GameObject.
* Only the Friendly GameObject decrements the score, not the Pole.

### TargetOnPole
* Holds the Target GameObject on a Pole GameObject.
* Only the Target GameObject increments the score, not the Pole.

### Target, Friendly
* Cubes with a height, width, and depth of 0.5.
* Target is white, Friendly is green.
* Have eponymous tags and Box Colliders to ensure collisions with Bullets.

## Camera
I wanted to make the camera possess collisions with walls so I added a Box Collider and Rigidbody to the XR > XR Origin (XR Rig) > Camera Offset > Main Camera. I also created the script cameraCol.cs.

### cameraCol.cs
* Has a list of tags for objects that the camera should collide with. For the Range scene, I added just the BarricadePart tag to the list, so the camera only collides with the Barricade (it shouldn't be able to leave the Barricade, so it doesn't need any other tags).
* In the Start function (which is called before the first frame), it initializes the previous position of the camera to be the position it starts in.
* In the Update function (which is called between each frame), it checks if the current position of the camera is more than 0.1 units away from the previous position. If so, it sets the previous position to be where it is currently at.
* When a collision happens, if the GameObject the camera collided with has a tag in the list of tags, it moves the position of the camera's parent back the difference away from the previous position. This effectively moves the camera back to the previous position. I did it this way, because Unity VR overrides the camera's transforms, so you can't transform the camera itself, you have to transform its container element.

