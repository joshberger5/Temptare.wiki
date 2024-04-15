# Seminar Project Description
### Definitions
* GameObject - the fundamental objects in Unity that represent characters, props and scenery
* Prefab - a template from which you can create new GameObject instances in the scene
* Component - the functional pieces of every GameObject
* Rigidbody - provides a physics-based way to control the movement and position of a GameObject

These definitions are from Docs.Unity3D.com.

## Code
### LaunchProjectile.cs (blaster)
Contains the mechanics for the blasters: spawning projectiles, keeping score, checking aim

**Variables:**
* projectilePrefab - sets the prefab to be used for the projectile, the Bullet prefab is currently used for every scene
* scoreKeeper - the GameObject that displays the score
* localScore - the score for the Range scene
* wasAimingAtFriendly - holds whether the player was aiming at a friendly target in the last frame
* isHeld - tells if the GameObject that has the script attached is being held by the user

**Methods:**
* FixedUpdate
  * runs every frame
  * checks if the user is aiming at a friendly target and counts if they are doing so
  * checks if the user is aiming at themself, if so, switches scenes
* pickedUp
  * switches isHeld to true
  * is called when the user picks up the GameObject containing this script
* putDown
  * switches isHeld to false
  * is called when the user drops the GameObject containing this script
* getIsHeld
  * returns isHeld
* Fire
  * spawns the projectile
* Update
  * displays the score on the scoreKeeper

### Projectile.cs (bullet)
- controls the speed
- holds an array of colors and randomly assigns one
- moves forward until a collision
- destroys on a collision and changes the score if a target was hit

**Variables:**
* speed
  * holds the speed the projectile should move
* colors
  * the array of potential colors for the projectile
* renderer
  * the projectile's renderer
* rb
  * the projectile's RigidBody
* warning
  * a warning display object

**Methods:**
* Start
  * runs before the first frame
  * initializes rb
  * makes the projectile ignore collisions with objects with certain tags
* ignoreCollisions
  * the helper method to ignore collisions


### FollowCamera.cs (score)
- makes the object perpetually stay in front and face the camera

### StartMovement.cs (red wall)
- on a collision (with a bullet), initiates the camera's movement

### CameraMovement.cs
- holds whether the camera's movement has been initiated
  - if so, moves the camera in a certain direction (default is forwards)
- when the camera collides with certain objects of certain tags, change an aspect of the camera
  - a tag is an identification name for an object
  - CameraDirectionChanger changes the direction (grabs the direction of the collided object)
  - CameraStopper stops the camera's movement in the position it is currently at

### PersistentVarHolder.cs

### BeenShot.cs

### FlipBodies.cs

### FlipBodyUp.cs

### RaiseBodies.cs

### RaiseBodyUp.cs

### ScenePicker.cs

### SelfHarmHandlerPos.cs

### RangeReset.cs

### TrainingCourseReset.cs

### DisplayAimedAtFriendly.cs

### DisplayFinalScore.cs

### CameraCol.cs (not used anymore)
- holds a list of tags for objects the camera should collide with
  - a tag is an identification name for an object
- holds the previous position of the camera
- if the position is more than 1/10 of a unit away from the previous position, updates the previous position to where it is now
- on a collision, moves the camera's container back to its previous position
- it only worked half the time
- you can't modify the position of the camera for unity vr
- the position of the camera isn't held in a traditional transform (moving forward would change x, y, z)
- I moved the player backwards a unit on a collision, obviously doesn't work if collision is to a different side
- I tried grabbing the direction of the velocity of the camera and moving -1 unit in the direction the camera was moving (didn't work)
- that's why I scrapped camera collisions and am making the user move along a track

## Prefabs
### Bullet
- sphere gameobject
- sphere collider
- rigidbody
- 9 different color options
  - red
  - orange
  - yellow
  - green
  - cyan
  - blue
  - purple
  - violet
  - white
- holds the projectile script

### Blaster:
- charcoal grey
- resembles an umbrella handle
- mesh was taken from the Unity VR (Core) Template in Unity Hub
- there is an attach point at the base of the handle where the user will hold it in their hand
- there is a spawn point (Start_Point) for the projectile (bullet)
- has a rigidbody
- has two box colliders to fit the shape of the object
- has the LaunchProjectile script attached
- is an XR grab interactable, so the user can equip it

### Barricade (unused)
- I made a barricade to resemble the Call of Duty: WWII firing range, when I was going to do camera collisions
- its basically 4 white walls, with a height of half of the camera's y-position
- each wall has a box collider

### Body
- resembles a (red or green) cardboard cutout of a person 
- 7 cubes:
  - head
  - torso
  - shoulders
  - right arm
  - left arm
  - right leg
  - left leg
- each cube had to have a tag (target or friendly) and a box collider for the bullet collision to work
- two different types: Body F and Body T

### Target 
- red cube
- has a box collider
- tag = target
- currently increases the score when shot

### Friendly
- green cube 
- has a box collider
- tag = friendly
- currently decreases the score when shot

### Pole
- pole to hold up the targets, with varying heights

### CameraDirectionChanger
- when the camera collides with this, the camera's direction is set to this' direction 
- transparent
- has a box collider
- tag = CameraDirectionChanger

### CameraStopper
- when the camera collides with this, the camera's direction is set to this' direction 
- transparent
- has a box collider
- tag = CameraDirectionChanger

### ScoreUI
- transparent canvas
- has two TextMeshPro objects with white text
- the top says, "SCORE"
- the bottom displays the score

## VR Scene
### XR (container)
- XR Interaction Manager: acts ans an intermediary between interactors (such as controller rays) and interactables (such as blaster)
- XR Origin
  - center of the worldspace in an XR scene
  - purpose is to transform objects and trackable features to their final position, orientation, and scale in the Unity scene
  - specifies an origin, a camera floor offset object, and a camera

## Training Course:
### Walls
- for the most part blank white cube with a height of 2 units, varying lengths, and a width of 0.25 of a unit
- each wall has a box collider

### Ground
- just a green plane object

## Unity Overview
### Collisions
- 4 types of colliders: static collider, rigidbody collider (dynamic or kinematic), trigger collider
- a rigidbody is a box container for an object that causes physics to affect the object
- static collider: gameobject has a collider but no rigidbody
- dynamic rigidbody collider: has a rigidbody and a collider and Is Kinematic is disabled
- kinematic rigidbody collider: same as dynamic but Is Kinematic is enabled (none in my scene)
- Is Kinematic sets whether collisions or joints will not affect the rigidbody
	- Is Kinematic == disabled means collisions and joints do affect the rigidbody
- trigger colliders don't cause collisions, detect colliders, call functions to initiate events 

## Materials
### Grass Green
### Light Green
### Transparent
### Red
