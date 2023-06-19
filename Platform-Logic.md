# Platform Logic

A platform contains several parts. The most important of which are the objects on the platform, the platform itself and the minigame button.

## The platforms and stairs
The platforms(and stairs) themselves are used to walk on. To check the collision with the platform Borders each platform adds a collision box to a list in Overworld.tsx. The player gets this list and checks for collision by moving forward checking if he is still inside any of the Box3s.

![image](https://github.com/OctoPi-Team/OctoPi/assets/62812264/e4f6d44e-2beb-4058-a2a4-52fe7844a51c)

## The Objects
The objects are loaded via DracoLoader and are in the compressed .glb format. They are used to decorate the platforms and they interact with the player by colliding with him.
The collision is realized by creating a Box3 around the Object, which then is added to a list inside Overworld.tsx. The player gets this list and checks for collision by moving forward looking for intersection with any of the collision boxes and if he collides he moves back again.

As default the collision box is created by the outer boundaries of the object. If the object is a special geometry a custom array of collision boxes can be passed to the ObjectLoader.

![image](https://github.com/OctoPi-Team/OctoPi/assets/62812264/907fd9e5-842b-4465-b603-af196413b451)

## The minigame button
The minigame button is used to start the corresponding minigame (and for the unfinished version repair the platform). Every button adds itself to a list which the player then gets and checks against. When the player is near(radius) to one of the buttons, the minigame scene is loaded.

To add another minigame this event needs to be replaced as can be seen with the existing game. The needed switch can be found inside Player.tsx.
In addition to that, the minigame itself needs to be added in the App.tsx enum and the minigame folder (as shown with the shipment minigame).

After completion of the minigame, the player position is set to the position of the platform by setting it through the function recieved by App.tsx. 