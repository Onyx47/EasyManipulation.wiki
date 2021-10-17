To set up a basic mechanical arm you will need:

- A programmable block
- A ship controller (cockpit, control seat or remote control)
- An arm (naturally :))

1. Load this script into your programmable block. The programmable block doesn't need to be a part of any groups.
2. Create a `Block group` with your controller block and all joints your arm is using. The `Block group` name has to contain a `Tag` specific to this arm. The default `Tag` is `[Arm]`. This can be changed in script settings in `Custom Data` of your PB. See [Settings]() for more info.
3. Recompile the script as needed (Check block details of the PB for any errors)
4. You're done! The script will do its best to bind sensible controls to all your blocks!
5. If you're unhappy with how your arm behaves (Too slow? Too fast? Using the keys you don't like?) see [Settings]() to learn how to tweak its behaviour to your liking.

> **Note:** once a joint is controlled by the script it will not allow you to change speeds or positions of joints from the terminal or using buttons / hotbar actions. You can, however, change any limits and / or rotor lock status.

### Notes for building:

- Due to how the game handles control input, your controller block **must** be on a dynamic grid. If you're building your arm on a static grid place your arm controller somewhere on the arm itself to make it dynamic.
- The controls that will be assigned to your joints depend on the orientation of the joint relative to your control block. If you're recompiling the script to make changes, it is recommended you restore your arm's position back to where it was placed initially. You can do this by restoring the arm to the default `Pose` called `Home`. See [Poses]() for more info.
- The script will only try to search for more blocks on consecutive grids. This means that you *cannot* have a rotor or a piston on your arm that's not a part of the controllable set of blocks, unless it's at the very end of the arm. If you absolutely need this you can set up a `Segment` that's never used. See [Segments]() for more info.