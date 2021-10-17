## Easy manipulation

**Easy Manipulation** allows you to easily build cranes, rotor turrets and any other type of mechanical arm using rotors, hinges and pistons and bind them to keyboard/mouse or controller controls with minimal setup while also being highly configurable.

## How it works

The script will attempt to bind the most logical controls to your arm depending on the relative position of your ship controller to the given block.

For example, placing your controller on top of a rotor will bind rotor to look left/right controls, so the controller will turn like it would if it were on a ship. Similiarly, placing the controller on top of a piston will bind the piston to <kbd>C</kbd> and <kbd>Space</kbd>, so the controller will travel up or down as if you were telling your ship to ascend or descend. All controls will also properly map to their controller equivalents.

The controls should be as intuitive as possible, working within game limitations. For reference, here is a table of how any joint will be mapped based on its orientation to the controller:

Block  | Block's head relative direction | Primary mapping           | Secondary mapping         | Tertiary mapping
-------|---------------------------------|---------------------------|---------------------------|-------------------
Rotor  | Up / Down                       | Look left / right         | Move left / right         | None
Rotor  | Left / Right                    | Look up / down            | Move forwards / backwards | Move up / down
Rotor  | Forwards / Backwards            | Roll                      | None                      | None
Piston | Up / Down                       | Move up / down            | Move forwards / backwards | Look up / down
Piston | Left / Right                    | Move left / right         | Look left / right         | Roll
Piston | Forwards / Backwards            | Move forwards / backwards | Look up / down            | Move up / down

The script will start binding controls from the first joint connected to the main grid, and will try to bind the primary control set to each joint. If that control is already used it will attempt to map to secondary controls and so on. If there are no mappings available those joints will not be mapped to controls. To handle this case, see [Segmenting]()

You can see which controls are in use by setting up a display to show current arm status. See [Displays]() for more info.

All pistons, rotors and hinges will respect angle and distance limits set by the game, and will not actively try to toggle rotor locks except when using **pause mode**. See [Pausing]() for more info.

The script will also not attempt to change the `Share inertia tensor` setting since toggling this option can lead to weird results at times. As such, it is left to you to find the settings that work the best for your use.

## Terminology

To avoid confusion, this guide will use the following terminology to describe different concepts:

- `Arm` refers to the whole of the controller part of the grid. Even if you build a two-armed robot, as long as it's controlled by a single controller and a single PB it is considered as a single `Arm`.
- `Block group` refers to a standard block group you create in-game using the grid terminal system
- `Tag` refers to text in format `[YourText]`. All `Block groups` you use to set up your arm need to contain this `Tag`
- `Joint` refers to any rotor, hinge or piston in your mechanical arm
- `Joint group` refers to a group of joints. While you create these by creating a new `Block group` containing specific tags in its name, the script treats these differently and allows you more control over your arm settings and functionality. See [Grouping]() for more info.
- `Arm segment` refers to a part of your arm. Each segment has separate settings and is controlled independently of other segments. See [Segments]() for more info.
