## Editor Introduction

Used to configure the mapping of physical keys related to the input system.

Click **Menu Bar -> Panel -> Input System** to open.

![image](https://github.com/shpz/InputSystem/assets/23391532/49a952b2-04e7-4fcd-8f22-72fd8e71f904)

## Action Mapping

![image](https://github.com/shpz/InputSystem/assets/23391532/d69fdada-dd70-4255-9bc9-58871d7fe14e)

Clicking the + button next to the title will add a new operation mapping in the operation mapping section.

In the first Jump operation mapping:
Jump represents the name of the operation mapping.

Clicking the + button will add a key mapping in the mapping.
Clicking the × button will delete that mapping.

There are two key mappings, SPACE and GamepadTouch1.
When users press these key mappings, it triggers the action bound to this operation mapping.

## Axis Mapping

![image](https://github.com/shpz/InputSystem/assets/23391532/92db1559-dbee-4da2-8257-103305c5f85c)

Clicking on + button next to title will add a new axis mapping in axis mappings section.

In first MoveRight axis mapping:
MoveRight represents name of axis mappping.

Clicking on + button adds a key binding in this mappping.
Clicking on × button deletes that binding. 

The key bindings KEY_D and KEY_A have scaling values 1 and -1 respectively. When users press these keys, their corresponding axis values are multiplied by their respective scaling values.


## Mobile Platform

![image](https://github.com/shpz/InputSystem/assets/23391532/30fd3000-40a7-4599-89cb-4e6cef165ea2)

Always Show Touch option if you want touch interface always displayed during gameplay. Otherwise, it depends on whether touch is supported by platform or not.

Default Touch Interface allows users to configure joystick and buttons mappings for touch interface as well as customize its appearance within prefab settings.


## Runtime

![image](https://github.com/shpz/InputSystem/assets/23391532/ac7bd8bf-9837-45be-99e3-e832f7dbcdc4)

Runtime Source Directory, relative to assets. Choose the directory where you want to store your source code.

Runtime Asset Directory, relative to assets/resources. Choose the directory where you want to store your assets.