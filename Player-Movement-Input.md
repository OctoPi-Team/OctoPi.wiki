We use different Control methods at the same time to assure every user is able to use the application right away.

# Joystick
Is fairly simple. We use the prebuild `react-joystick-component`. It interacts with the player movement by passing in the vector of its drag. 


# Free-Touch
Is the most advaned and most intuitive version. It uses The vector from the Player to the touch event to move the player into that direction just like the joystick does.

# Keyboard
For development and usage at the PC we also included Movement with the Keyboard by allowing the user to move with the arrow keys. The 8 direction that can be composed from the 4arrow keys are than translated into movement vectors just like in the other two options.
