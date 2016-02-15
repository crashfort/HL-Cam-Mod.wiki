# Half-Life: Observing Force

###  Commands
* `hlcam_startedit` - Start editing. This command tries to connect to the external editing program. You can still create cameras and triggers without it but will not be able to remove them or change their values.
* `hlcam_stopedit` - Stops editing and enables normal game mode.
* `hlcam_shutdown` - Completely shuts down the editing process and disconnects the external editing program. You should not need to use this, but it's here.
* `hlcam_firstperson` - Disables the active camera and resets the view back to the player.
* `hlcam_savemap` - Saves current cam info into MapCams directory with a file matching the map name.
* `hlcam_autosave [0 / 1]` - Enable automatic saving when in edit mode.
* `hlcam_autosave_interval [30+]` - Delay between automatic saves, must be 30 seconds or more.
* `hlcam_createcamera` - Create a camera from the current player position and viewangles.
* `hlcam_createcamera_named [name]` - Create a single named camera from the current player position and viewangles.
* `hlcam_render_cameratext [0 / 1]`- Render camera IDs on screen at their positions. Named cameras also show their target entity name.
* `hlcam_render_playerping [0 / 1]` - Render help arrow above player head.
* `hlcam_render_playerping_hidden [0 / 1]` - If above command is enabled, the arrow only shows if the player is obstructed.
* `+hlcam_aimbeam` - Show aim guide beam. It may not be so accurate as it projects from the player weapon.
* `hlcam_aimbeam_toggle` - Toggles aim beam if you don't want to hold its bound key down.
* `hlcam_aimspot [0 / 1]` - Shows the end point of where the player is currently aiming.

### External editing
Removal of triggers and cameras and editing of values is done in this program. It needs to be launched before editing mode is activated in game, then it automatically connects. It contains a tree list of all cameras and triggers. A trigger must be linked to a camera so cameras are always the root items. A named camera does not have any triggers so they do not have child items. Triggers cannot currently be edited.

Once a camera has been selected its editable values will show up in a property grid. Other ways of interacting with a camera is right clicking it in the tree list. This will open a menu with the following options:
* `Set view to this camera` - You can use this to preview this camera. It's recommended to use this feature when you edit values. When you change a value you can press this again to see the changes you've made.
* `Move to this camera` - Moves the player to where this camera is.
* `Adjust this camera` - Start adjusting this camera, it will allow you to set a new position and angle.
* `Add trigger this camera` - Only works if it's not a named camera, this allows you to add another trigger that can activate this camera.
* `Go to first person` - Go back from camera previewing, this returns back to first person.
* `Remove` - Remove this camera and all its triggers if its not named.
 
Triggers can also be right clicked in the tree list, they have the following options:
* `Move to this trigger` - Move to the center point of this trigger.
* `Remove` - Remove this trigger from its camera.
 
Selecting a camera or trigger in the editing program will also select it in game. Likewise selecting a trigger in game will select it in the application.

### How to use
Once in editing mode you can use `hlcam_createcamera` or `hlcam_createcamera_named [name]` to create a camera from the players current position and viewangles. If it's a named camera, the name should match the name of an entity in the map. If it's a normal camera, this will set you in a mode where you need to create a trigger. Press and hold your attack key (normally mouse1) to set the first trigger corner, release to set the second point. If you are connected to the editing program it will update of your newly created objects. If you are unsure of a name to use for a named camera, its value can be changed in its properties, along with these other options:

* `Name` - Only visible if this is a named camera. This should match the name of another entity in the map that gets fired. Multiple entities can have the same name in Half-Life and they all get fired at the same time. This also means this camera gets set as the active camera.
* `Activate type` - Not editable, shows how this camera is activated. Either by name or by user trigger.
* `Plane type [Both / Horizontal / Vertical]` - Restrict looking in these directions.
* `Look at [Angle / Player / Target]` - Looking at an angle or the player. Selecting "Target" here will reveal specific options for this where you have to set the name of the entity to look at.
* `Attach to target [No / Yes]` - Attach to an entity. This is still experimental. Activating this will reveal specific options for this where you have to set the name of the entity to attach to. You can also set an offset point.
* `Zoom [None / In / Out / On distance]` - Zoom options. "On Distance" is currently not enabled. Zooming in and out has some options you can set: The duration it should take in seconds, the destination FOV the animation should end at, and the smoothing method. The available methods are `Linear` and `Smooth`.
* `Position` - Not editable, shows this camera's current position.
* `Angle` - Not editable, shows this camera's current angles.
* `FOV` - This camera's FOV. Updates realtime in game if it's currently in preview.
* `Speed` - Rotation speed, higher values tracks the target better.

### Interprocess Disconnector
This program can be used to clean up after either program if they did not shut down properly.