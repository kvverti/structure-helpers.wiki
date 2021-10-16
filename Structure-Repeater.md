The Structure Repeater vertically repeats a given block state. This can be used for generating pillars that support a floating structure or wires that support a hanging structure.

![The Structure Repeater GUI. The display shows a termination of "surface" with repetitions of oak fences between 0 and 40.](https://raw.githubusercontent.com/kvverti/structure-helpers/gh-pages/wiki/repeater_gui.png)

### Termination

In order to prevent unbounded repetition, the Structure Repeater allows one to configure the minimum and maximum number of repetitions. Within this range, the Structure Repeater can use one of two conditions to stop repeating.
 - **Surface**: Repetition stops at the first solid opaque block. This is the default termination.
 - **Random**: Repetition stops at a uniformly chosen block between the minimum and maximum.

## Mode

The only mode currently implemented is the Single mode, which generates a single block column using three block states.
 - Base (optional): The block state of the first repetition (closest to the Repeater). If not specified, this is the same as the fill state.
 - Cap (optional): The block state of the last repetition (farthest from the Repeater). If not specified, this is the same as the fill state. If there are less than two repetitions, then the cap state is not used.
 - Fill: The block state to use for all other repetitions. If there are less than three repetitions, then the fill state is not used.