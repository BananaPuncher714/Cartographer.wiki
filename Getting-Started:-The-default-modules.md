# What are these "modules"?
Cartographer comes with built in modules for each map that can be turned on and off individually per map. They allow for special integration with other plugins, or with cool vanilla features that are best viewed on a map. Here is the list of modules included by default:
* Waypoints
* Radar
* Display
* Kingdoms+
* FactionsUUID
* Towny
* WorldGuard
* Citizens
* Quests
* WorldBorder
* Playerheads
* Cursor
* Beacon
* Markers
* GriefPrevention
* Shaders
* MythicMobs
## Waypoints:
### Description:
Create and remove waypoints anywhere in your world! You can use waypoints for survival purposes, public waypoints, staff waypoints, or discoverable waypoints. In addition to being awesome, there is an easy to use GUI for all players.
### Commands:
/waypoints <create|open|refresh> ...
* **waypoints create <name> [x] [z]** - Create a waypoint with the given name, and optionally with the X and Z coordinates
* **waypoints open** - Open the waypoints GUI
* **waypoints refresh** - Refresh all the waypoints saved on disk.
### Permissions:
* **cartographer.waypoints.use** - Allows you to use waypoints, true by default;
* **cartographer.waypoints.create** - Allows you to create waypoints, true by default;
* **cartographer.waypoints.teleport** - Lets you teleport to waypoints;
* **cartographer.waypoints.staff** - Lets you toggle staff mode on waypoints;
* **cartographer.waypoints.public** - Lets you toggle the public status on waypoints;
* **cartographer.waypoints.admin** - Lets you do all waypoint stuff;
* **cartographer.waypoints.bypass.limit** - Lets you bypass the maximum waypoint limit