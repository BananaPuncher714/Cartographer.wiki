# Waypoints:
## Description:
Create and remove waypoints anywhere in your world! You can use waypoints for survival purposes, public waypoints, staff waypoints, or discoverable waypoints. In addition to being awesome, there is an easy to use GUI for all players.
## Commands:
/waypoints <create|open|refresh> ...
* **waypoints create <name> [x] [z]** - Create a waypoint with the given name, and optionally with the X and Z coordinates
* **waypoints open** - Open the waypoints GUI
* **waypoints refresh** - Refresh all the waypoints saved on disk.
## Permissions:
* **cartographer.waypoints.use** - Allows you to use waypoints, true by default;
* **cartographer.waypoints.create** - Allows you to create waypoints, true by default;
* **cartographer.waypoints.teleport** - Lets you teleport to waypoints;
* **cartographer.waypoints.staff** - Lets you toggle staff mode on waypoints;
* **cartographer.waypoints.public** - Lets you toggle the public status on waypoints;
* **cartographer.waypoints.admin** - Lets you do all waypoint stuff;
* **cartographer.waypoints.bypass.limit** - Lets you bypass the maximum waypoint limit
## Config:
```YAML
maximum-waypoints: 5			# The maximum amount of waypoints that each player can make	

default:						
    discover-range: 10			# The default radius for players to discover 'discoverable' waypoints
    discover-visibility: HIGHLIGHTED	# The visibility of discovered waypoints: HIGHLIGHTED, HIDDEN, or VISIBLE
    visibility: VISIBLE			# What the default visibility of created waypoints are
    locked: false			# Whether or not the waypoints visibility can only be changed by the owner
    icon: WHITE_CIRCLE			# The default icon for all waypoints
    
show-discover-message: true		# Whether or not it should notify the player when they discover a waypoint
```