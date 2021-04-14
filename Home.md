# Welcome to the PPIT-Project wiki!

### This week (15/02/21)(Victor) I was working on getting the player moving and setting up the main camera so it follows the player around. I also set up a sample scene to test the player movement. I noticed that the player was walking through obstacles on the screen so I had to look up how to stop this. I resolved this issue by adding colliders to the players, the trees and rocks.

### This week (22/02/21)(Victor) we ran into difficulty when my partner Darragh tried pushing the changes he made up to github. He was working on the first person functionality and how to get the player to shoot.

### This week (8/03/21)(Victor) I created a gun model and added a first person view to the player and gave the player 360 rotation and movement. I fixed the issue of reverse rotation by adding a minus on front of cameraRotation in the PlayerMotor script. I am currently working on installing the multiplayer HLAPI for networking in the game. I have also prefabbed the player I created.

### This week (15/03/21)(Victor) I was working on the physics behind getting the player to fly and I also added a camera lock to stop the player from look to far up or down.

### This week (28/03/21)(Victor) I created a class for shooting and weapons, I changed the project settings so the player shoots on click instead of with left ctrl. I created layers for local and remote player and gave the players a unique identifier so we can keep track of what players have been hit/taken damage. I have also created and customized a player model and I am currently trying to get a particle system to work for the thrusters. (06/04/21) I fixed the particle system for the thrusters now it has smoke coming out like a jetpack. I downloaded these assets from the asset store (Particle pack). 

### This week (04/04/21)(Victor) I created a game manager taking in the players network ID and transforming it into a player ID. I also worked on setting up a system for applying damage to the players when they are shot. I have also worked on making the player respawn a few seconds after he has died.

### This week (11/04/21)(Victor) I worked on making the player look better by disabling the player graphics so when the game is running and the player is flying around we do not see the inside of the players helmet/armor. I then downloaded a suitable crosshair off google images and created a PlayerUI and canvas and added the photo to it then prefabbed the playerUI and then added it to my player using the serializedfield I created in the playerSetup script. I also downloaded a gun model and added some materials and customized it, I deleted my previous model I had made and replaced it with this new gun created by Sameen Ibne. I was having problems with the gun clipping off the plane and surrounding objects so I created another camera and labelled it weaponCamera and this camera is in charge of drawing the only the weapon and this solved my problem. 
