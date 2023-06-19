We use different Control methods at the same time to assure every user is able to use the application right away.

# Joystick
Is fairly simple. We use the prebuild `react-joystick-component`. It interacts with the player movement by passing in the vector of its drag. 


# Free-Touch
Is the most advanced and most intuitive version. It uses the vector from the Player to the touch event to move the player into that direction, just like the joystick does.

# Keyboard
For development and usage at the PC we also included movement with the keyboard by allowing the user to move with the arrow keys. The 8 directions that can be composed with the 4 arrow keys are then translated into movement vectors, just like in the other two options.
