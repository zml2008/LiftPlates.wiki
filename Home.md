LiftPlates
==========
LiftPlates is a small plugin for Bukkit (and soon Spout) that provides moving elevators constructed with pressure plates and special control blocks. This plugin was inspired by the no longer maintained Elevators plugin, though with quite a few major differences.

Configuration
-------------
The configuration for LiftPlates is stored in plugins/LiftPlates/config.yml. Remember to use four spaces for indentation, not tabs! The options are:

* Setting: recursive-lifts
  **Default**: _true_
  Whether to treat a bunch of pressure plate lifts next to each other with the same base block type as the same lift
* Setting: special-blocks
  **Default**: See the [special blocks wiki page](wiki/Special_Blocks)
  Allow configuration of which block types have special functionality
* Setting: max-lift-size
  **Default**: _5_
  The maximum distance from the triggered pressure plate to look for blocks of the same type
  
Commands
--------
* **/liftplates <reload|version>** General administration command
    * **/liftplates reload** Reloads the configuration of LiftPlates
    * **/liftplates version** Gives the version of LiftPlates currently in use