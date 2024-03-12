## Brainstorm:
### Movement:
I think it would be very constraining to rely on the VR headset user's movement to control the camera. I desire to make scenes fairly large, so if I relied on the user's movement, then they would have to clear off a large area to be able to adequately experience the game. One solution to this that Unity provides is locomotion. There is a Locomotion System and a Continuous Move Provider which would allow the user to move around using the joysticks. However, I have not been able to get collisions to work when the Continuous Move is being used, so that is not a viable option. Another option would be to use the Teleportation Provider. This would ensure collisions would work, because I would be choosing where the user could teleport and I wouldn't put it through a wall. However, I do not like this option, because I want to add bullets being shot at the user and the user would potentially be able to teleport past a bullet about to hit them. Also, the user would only be able to shoot from one angle at a time. Therefore, this solution is also not viable. The solution I think would be viable is to replicate the Men in Black: Alien Attack ride at Universal. The user can look around, but their movement is along a predetermined track and they shoot at objects as they go past. One thing I need to figure out is how to disable the VR camera's movement, but I have a few ideas.

### Scene Idea:
I grew up playing Call of Duty: Modern Warfare II. One of my favorite aspects of the game was the training course. Basically, you are timed as you run through a course shooting posters of hostiles and avoiding ones of civilians as they pop up in front of you. To complete the course, you have to shoot all of the hostile posters and shoot none of the civilian posters. Also, if I remember correctly, you immediately lose once you shoot a civilian poster. Since I had so much fun playing it and think it is a reachable goal, I want to base my video game off a combination of the training course and the Men in Black ride.

How I want to model my video game:
* You are not timed.
* You move through the building along a predetermined track.
* You get scores for shooting the hostiles as you move past.
  * I might make all the scores the same OR vary them based on the size of the hostile and/or its distance from the user.
* The game ends if you shoot a friendly target.
  * I might add friendlies shooting other hostiles in front of you, but I will definitely make friendly targets.
* Add hostile targets that shoot at the user.
* Maybe add options customizations for the user's gun, bullet colors, movement speed, etc.
* ...

I wrote my literature review on 

