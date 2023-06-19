# Shipment Minigame

contains a input-tube and a hopper for the winning animation and the tiles with tubes for the gameplay.

# gameplay
Each tile a has a type that is used to determine the direction to check if its a valid solution. The Logic of the game can be found inside the Grid.tsx file. The clicking is handled by the Tiles themselves and they then trigger the movement inside the Grid. After each change the Grid checks for victory and if it is a winning configuration the winning screen is shown within the ShipmentGame.tsx.
In addition to that the Winning animation is triggered by the FinalTube.tsx

# win animation
The winning animation is triggered by a win within the Grid.tsx. 
It is realized thorugh the Sphere.tsx inside the FinalTube.tsx. It uses all the Tubes from the Grid to calculate the rolling ball by their direction vectors.

# UI elements
Are located inside the ShipmentGame.tsx. The same Elements as in the Overworld are used. (NavigationButton, InfoButton) In addition to that the WinScreen.tsx component is used.




