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
  * Runs every frame
  * Checks if the user is aiming at a friendly target and counts if they are doing so
  * Checks if the user is aiming at themself, if so, switches scenes
* pickedUp
  * Switches isHeld to true
  * Is called when the user picks up the GameObject containing this script
* putDown
  * Switches isHeld to false
  * Is called when the user drops the GameObject containing this script
* getIsHeld
  * Returns isHeld
* Fire
  * Spawns the projectile
* Update
  * Displays the score on the scoreKeeper

### Projectile.cs (bullet)
Controls the mechanics for the projectiles once they are spawned

**Variables:**
* speed
  * Holds the speed the projectile should move
* colors
  * The array of potential colors for the projectile
* renderer
  * The projectile's renderer
* rb
  * The projectile's RigidBody
* warning
  * A warning display object

**Methods:**
* Start
  * Runs before the first frame
  * Initializes rb
  * Makes the projectile ignore collisions with objects with certain tags
* ignoreCollisions
  * The helper method to ignore collisions
* FixedUpdate
  * Moves the projectile forwards
* OnCollisionEnter
  * Handles what happens when the projectile collides with an object it isn't ignoring
  * If the projectile hits a hostile target, then it increases the score by one
    * If the user is not in the Range scene, then it increases the score that keeps its value from scene to scene
    * If they are, it increases the score that does not roll over to the next scene
  * If the projectile hits a friendly target, it does on of two things
    * If the user is not in the Range scene, it switches the scene
    * If the are, it displays a warning
  * Finally, if the projectile hits a ScenePicker (an object similar to a hyperlink), then it switches to the corresponding scene


### FollowCamera.cs (score)
Makes the object perpetually stay in front and face the camera, this class was made to display the score in front of the user's face

**Variables:**
* camera
  * The camera to follow

**Methods:**
* Update
  * Sets the object's position to be a little further forward than the camera
  * Sets the object's rotation to be looking at the camera 

### StartMovement.cs (red wall)
When this object collides with another object, it starts the camera's movement

**Variables:**
* camera
  * The camera to follow

**Methods:**
* OnCollisionEnter
  * Calls the camera's Move method

### CameraMovement.cs
Moves the camera and decides an action to perform when the camera collides with specific objects

**Variables:**
* move
  * Holds whether the camera should move or not
* moveDirection
  * Holds the direction the camera should move
* moveAmount
  * Holds the amount the camera should move each frame
* blasters
  * An array of the blasters in the scene

**Methods:**
* Move
  * Sets move to true
* Update
  * If move is true
    * Moves the camera the specified amount and direction
    * And checks if the user is holding at least one blaster
* OnTriggerEnter
 * Holds the actions to perform on collision
    * If the camera hits a CameraDirectionChanger, it changes moveDirection to the direction the CameraDirectionChanger is facing
    * If the camera hits a CameraStopper, it stops the camera
    * If the camera hits a CameraBodyFlipper, it flips up the nearby bodies
    * If the camera hits a CameraBodyRaiser, it moves the nearby bodies above ground
    * If the Camera hits a CameraWinInvoker, it loads the Win scene

### PersistentVarHolder.cs
Holds the variables that should keep their values from scene to scene

**Variables:**
* Instance
  * a static Instance of the class to hold the variables
* score
  * holds the score, which should keep its value from scene to scene
* aimedAtFriendlyCount
  * holds the number of times the user aimed at friendly targets, which should keep its value from scene to scene

**Methods:**
* Awake
  * makes sure there is only one instance of this class

### [BeenShot](https://github.com/joshberger5/Temptare/blob/second/Assets/BeenShot.cs) (Friendly Target)
Holds whether the friendly target has been shot already in order to display the warning only one time for each friendly target in the Range scene

**Variables:**
* beenShot
  * Tells whether the object has been shot yet or not

**Methods:**
* setBeenShot
  * Sets beenShot to true
* getBeenShot
  * Returns beenShot, since it is a private boolean

### FlipBodies.cs (CameraBodyFlipper)
Sets flip to true in FlipBodyUp.cs for each body in the given array

Used by a CameraBodyFlipper to flip nearby bodies when the user gets near them

**Variables:**
* bodies 
  * the array of bodies (targets) to flip

**Methods:**
* flip
  * sets flip in each target's attached FlipBodyUp.cs to true

### FlipBodyUp.cs
Flips the body (target) up

**Variables:**
* flip
  * holds whether the body should flip

**Methods:**
* Update
  * rotates the body from 0 degrees to 90 degrees over time

### RaiseBodies.cs (CameraBodyRaiser)
Sets raise to true in RaiseBodyUp.cs for each body in the given array

Used by a CameraBodyRaiser to raise nearby bodies when the user gets near them

**Variables:**
* bodies
  * the array of bodies (targets) to raise

**Methods:**
* raise
  * sets raise ain each target's attached RaiseBodyUp.cs to true

### RaiseBodyUp.cs
Raises the body (target) up

**Variables:**
* raise
  * holds whether the body should be raised up

**Methods:**
* Update
  * moves the body to be fully above ground, rather than hidden under the ground

### ScenePicker.cs
On collision with a bullet, load the corresponding scene

**Variables:**
* scene
  * holds the name of the scene to go to 

**Methods:**
* OnCollisionEnter
  * when the object is shot by a bullet, goes to the corresponding scene

### SelfHarmHandlerPos.cs
Makes the SelfHarmHandler follow the camera

**Variables:**
* camera
  * the camera to follow

**Methods:**
* Start
  * Makes the top of the SelfHarmHandler to be located at the user's head
  * Makes the back of the SelfHarmHandler's height to be from the user's head to the ground
  * repostions the back of the SelfHarmHandler
* Update
  * Makes the SelfHarmHandler's x and z positions mirror the camera
  * Makes the SelfHarmHandler face the same direction as the camera

### RangeReset.cs
Resets the Range's score when the scene is loaded

### TrainingCourseReset.cs
Resets the score and number of times the player aimed at a friendly target on startup of the TrainingCourse scene

### DisplayAimedAtFriendly.cs
Adds the number of times the user aimed at friendly targets to the message the script is attached to

### DisplayFinalScore.cs
Adds the score to the message the script is attached to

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
- a spherical GameObject that is spawned by the Blaster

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

### Barricade
- 4 white walls to surround the user, with a height of half of the camera's y-position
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
- two different types: Body F (green) and Body T (red)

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
- when the camera collides with this, the camera's direction is set to the direction of this object
- transparent
- has a box collider
- tag = CameraDirectionChanger

### CameraStopper
- when the camera collides with this, the camera's movement is stopped
- transparent
- has a box collider
- tag = CameraStopper

### CameraBodyFlipper
- when the camera collides with this, the nearby bodies (targets) are flipped up
- transparent
- has a box collider
- tag = CameraBodyFlipper

### CameraBodyRaiser
- when the camera collides with this, the nearby bodies (targets) are raised up
- transparent
- has a box collider
- tag = CameraBodyRaiser

### CameraWinInvoker
- when the camera collides with this, the Win scene is loaded
- transparent
- has a box collider
- tag = CameraWinInvoker

### ScoreUI
- transparent canvas
- has two TextMeshPro objects with white text
- the top says, "SCORE"
- the bottom displays the score

### SelfHarmHandler
- a transparent object that is directly behind the user so if they aim at themself, it can be detected
- if it is aimed at, the SuicidePrevention scene is loaded

### WarningCanvas
- a message telling the user not to shoot friendly targets
- spawned above a freindly target if the user shoots it in the Range Scene

## VR Scene
### XR (container)
- XR Interaction Manager: acts ans an intermediary between interactors (such as controller rays) and interactables (such as blaster)
- XR Origin
  - center of the worldspace in an XR scene
  - purpose is to transform objects and trackable features to their final position, orientation, and scale in the Unity scene
  - specifies an origin, a camera floor offset object, and a camera

## Training Course:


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
