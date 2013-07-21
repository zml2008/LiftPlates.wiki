LiftPlates uses a few special blocks to determine the action an elevator should take at a specific height. Special blocks are placed at the edge of a lift and take effect when the elevator is at the height they are at.

The Blocks
----------
**Delay**: This block delays the motion of an elevator for 2 cycles, as specified in the configuration<br>
*Material*: Iron Block

**Station**: This block makes the specified height an elevator station. The elevator traveler has to retrigger the pressure plate to continue travelling. If the traveller departs the elevator in between floors, the elevator will return to the previous station. If a pressure plate is placed on this block, stepping on the pressure plate will bring the attached elevator to the given floor.<br>
*Material*: Gold Block 

**Stop**: Entirely prevents the lift from moving in a certain direction<br>
*Material*: Obsidian to prevent upwards motion, ice to prevent downwards motion