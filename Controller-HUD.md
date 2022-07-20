## Overview
The Controller HUD is a system spanning across multiple scripts. I will describe here how each of them relates to each other and explain how you can leverage it to expose in-game object parameters without having to create the UI for it.

This system solves the problem of not having to create individual HUD panels for each interactable GameObject, like stars, for which you want to expose the parameters to the user.
Hence, this system will dynamically generate a HUD panel next to the controller as the user interacts with different objects.
The HUD panel will be filled from basic UI elements for which there are premade assets called _Prefabs_ under `Resources/HUD`.

## Implementation Details