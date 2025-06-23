# Player Movement
* Basic Movement via WASD
* First-Person Perspective
* Camera Movement via Mouse Controls

# Player Interactions
* Not implemented yet

# Environmental Interactions
* Objects tagged with "Interactable" have an outline when hovered with the crosshair
* If Player presses "E" -> Object is freely rotate-able and Player Position is locked until "E" is pressed again
* Objects tagged with "SceneChanger" (for now a basic Door) change between Scenes

# Puzzle Mechanics
* Not implemented yet

# UI & Menu

## Start Menu
![image](https://github.com/user-attachments/assets/830d4d61-371e-451d-9142-5f066bb4d4bd)

* Screenshot form inside the game as background
* Buttons for starting the game and exiting the game
* Button that opens up a info panel with all the controls 

## Info Screen
* Simple screen explaining the Controls of the game

## Victory Screen
![image](https://github.com/user-attachments/assets/6cd1878d-a581-4ac1-8502-51465d5c5a05)

* Simple victory screen with a sale poster of the AutomaBro
* Button to get back to the main menu

## Game Over Screen

* Simple Game over screen with backgorund and character png
* Button to get back to the main menu and button to exit the game

## Inventory
![image](https://github.com/user-attachments/assets/5af9dae5-e0dd-4f5a-90f8-9ffa0daa0e0b)

* Inventory panel that gets toggled on and off by the corresponding input
* Inventory Area with slots that adapt to whatever you pick up, via an slot template that gets generated upon pick up
* Inspection area where the choosen item uses the same inspection mechanic from our in-world inspection feature
* Euipping and unequipping from within the inventory panel
* Dropping the item from within the inventorz and generatiung a new instance of it via the prefab




## Timer
![image](https://github.com/user-attachments/assets/a3d63fa3-a211-49c4-bc0d-75aeb05cc3b8)

* Simple timer mechanic that displays the time in minutes and seconds
* Can be adjusted easily in the inspector
* Triggers game over upon hitting 0






























