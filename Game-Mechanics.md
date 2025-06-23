# Player Movement
* Basic Movement via WASD
* Crouching with Ctrl
* First-Person Perspective
* Camera Movement via Mouse Controls

# Environmental Interactions
* Objects tagged with `Interactable` or `InventoryItem` have an outline when hovered with the crosshair
* If Player presses `E` -> Object is freely rotate-able and Player Position is locked until `E` is pressed again
* If player presses `X` in the inspection view or Click it with the left mouse button in the world the item gets put into the inventory
* Objects tagged with `SceneChanger` change between Scenes
* Objects that are equippable can be used to interact with other objects, e.g. key opens the lock.

# Puzzle Mechanics

## Room Part 1

### Locked Chest
* Interactable rotating lock with 3 digit code
* Code can be set in the inspector
* Chest holds items withing custom colliders

### Screw Box
* Box with 4 different types of screws
* Screws get set to `isUnscrewed` if interacted with the right screwdriver type equipped and retagged as `InventoryItem` to be able to be picked up
* Upon completion further input gets blocked

### Bulb Engine
* Two puzzles in one - first reusing the screws and then using the interactable lightbulbs scattered around the room
* Equipped Screws need to match the type assigned to the screw sockets and only then get placed. If all are correct the bulb puzzle on top will be interactable. As well as the bookshelf will be interactable as well.
* Lightbulbs get placed into the fixtures that can be assigned in the inspector as isCorrect. Lightbulbs in the correct spot chnage color to yellow giving it a light up effect. 
* Symbols above the lightbulbs reveal the code for the bookshelf.

### Book Shelf Door
* 8 Books with the same symbols as the Bulb Engine are scattered across the shelf
* Books are selectable and pulse light yellow when selected
* When interacted again deselect the book
* 4 Books must be selected for the input to be recognised
* Books are compared to the list with the pre assigned books, if correct triggers bookshelf to slide out of the way
* If the List is not correct Prompt tells the player to try again
* List gets reset after fail and filled again with new input
* Upon completion further input gets blocked

## Room Part 2

### Potion Table
* 5 interactable ingredients
* Upon click fly to a designated triggerzone inside/above the cauldron
* When recipe is not correct resets all the ingredients to their original place
* When the recipe is correct, a copy of the sugar is spawned ontop of the triggerzone
* When clicking the sugar it flies to the adjacent BroBot moddel and trigges the gear inside of him to slide out

### Locked Box
* Key for this is hidden inside the drawer that gets opened by completing the Tank Engine puzzle
* Lock gets removed after being interacted with the equipped key and opens upon interacting with a click


### Tank Engine
* 4 Interactable Valves, 1 reset button
* Gauge with rotating pointer
* Valves get assigned different values in the inspector 
* Once the target range is reached puzzle does not take further input and is set to `isTankPuzzleSolved = true` and opens the locked desk drawer in the other room
* Button to reset the pointer to its starting position

### End Door
* Puzzle Door Fram with 10 interaction points to place the cogwheel
* Tyoe of Cogwheel must match the type given to the CogwheelSpot
* when all are in the correct sppot triggers rotation of the door


# UI & Menu

## Start Menu
![image](https://github.com/user-attachments/assets/830d4d61-371e-451d-9142-5f066bb4d4bd)

* Screenshot form inside the game as background
* Buttons for starting the game and exiting the game
* Button that opens up a info panel with all the controls 

## Info Screen
![image](https://github.com/user-attachments/assets/0668fa60-350f-4ace-8405-7e43cd8cb8cb)

* Simple screen explaining the Controls of the game

## Victory Screen
![image](https://github.com/user-attachments/assets/6cd1878d-a581-4ac1-8502-51465d5c5a05)

* Simple victory screen with a sale poster of the AutomaBro
* Button to get back to the main menu

## Game Over Screen
![image](https://github.com/user-attachments/assets/b1eda81f-150c-42ff-b8f8-1cdcfd900a55)

* Simple Game over screen with background and character png
* Button to get back to the main menu and button to exit the game

## Inventory
![image](https://github.com/user-attachments/assets/5af9dae5-e0dd-4f5a-90f8-9ffa0daa0e0b)

* Inventory panel that gets toggled on and off by the corresponding input
* Inventory area with slots that adapt to whatever you pick up, via an slot template that gets generated upon pick up
* Inspection area where the choosen item uses the same inspection mechanic from our in-world inspection feature
* Euipping and unequipping from within the inventory panel
* Dropping the item from within the inventory and generating a new instance of it via the prefab


## Timer
![image](https://github.com/user-attachments/assets/a3d63fa3-a211-49c4-bc0d-75aeb05cc3b8)

* Simple timer mechanic that displays the time in minutes and seconds
* Can be adjusted easily in the inspector
* Triggers game over upon hitting 0


# Class Diagram (Open in new tab to inspect in detail)
![include](https://github.com/user-attachments/assets/9206dae0-e1a8-4c00-9b74-3fe7c816ab3a)

