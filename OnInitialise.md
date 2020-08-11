This event is called once per map load. Use this event to get your mod initialised and ready for use.

Parameters:

 - **MapType**: A string defining which map the player is currently on: `SpaceRig`, `MissionMining`, `MissionEggs`, `MIssionPointExtract` (yes, there's currently a typo), `MissionSalvage`, `MissionElimination`, or `Unknown`.

 - **LocalPlayer**: The controller of the local player, use this controller for handling input (you can't simply assume player 0 is the local player).