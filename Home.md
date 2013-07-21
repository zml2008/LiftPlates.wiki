LiftPlates
==========
LiftPlates is a small plugin for Bukkit (and soon Spout) that provides moving elevators constructed with pressure plates and special control blocks. This plugin was inspired by the no longer maintained Elevators plugin, though with quite a few major differences.

Configuration
-------------
The configuration for LiftPlates is stored in plugins/LiftPlates/config.yml. Remember to use four spaces for indentation, not tabs! The options are:

* Setting: recursive-lifts<br>
  **Default**: _true_<br>
  Whether to treat a bunch of pressure plate lifts next to each other with the same base block type as the same lift
* Setting: special-blocks<br>
  **Default**: See the [special blocks wiki page](wiki/Special_Blocks)<br>
  Allow configuration of which block types have special functionality
* Setting: max-lift-size<br>
  **Default**: _5_<br>
  The maximum distance from the triggered pressure plate to look for blocks of the same type
* Setting: lift-height<br>
  **Default**: _2_<br>
  The number of blocks to include in a lift vertically
  
Commands
--------
* **/liftplates <reload|version>** General administration command
    * **/liftplates reload** Reloads the configuration of LiftPlates<br>
      **Permission:** ```liftplates.reload```
    * **/liftplates version** Gives the version of LiftPlates currently in use<br>
      **Permission:** ```liftplates.version```
* **/mklift [location] <up|down>** Create a new lift at the specified location in the up or down directions<br>
  **Permission:** ```liftplates.lift.new```
* **/islift <location>** Tells whether the pressure plate at ```location``` is a lift<br>
  **Permission:** ```liftplates.lift.exists```
* **/lslifts [world]** List all the lifts in the given world.<br>
  **Permission:** ```liftplates.lift.list```