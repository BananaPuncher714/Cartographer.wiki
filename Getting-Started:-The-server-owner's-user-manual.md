# Where do I even start?
Once you install Cartographer on your server, choose a nice place to set the center of a map, and type in `/setmapcenter <id>` where `<id>` is the id of a new map that you choose. Then, get out a map and you're all set to go! This is the easiest way to set up a minimap on your server, and you can create multiple maps by using the `/setmapcenter` command wherever you want.
# Great, so what's next?
## The config
Cartographer has one main config located at `/plugins/Cartographer/config.yml` which holds the global options for configuration.
```YAML
# Cartographer config	
config-version: 1.0	
map-load-speed: 5	# The amount of chunks per tick which are processed. Lowering this will decrease CPU usage
selector-delay: 0	# The time in milliseconds between refreshing map selectors
debug: false		# Debug for the dev
map-bug: false		# Enable this if you use 1.10 or below, as there is a bug where dying or changing worlds will freeze your map
circular-zooming: false	# Allows you to cycle through the zooms from lowest -> highest and vice versa
zoom-actions:		
    right: ZOOM_OUT	# What right clicking the map does, the 3rd option is `NOTHING`
    left: ZOOM_IN	# What left clicking the map does
world-whitelist: false	# Whether or not the list of worlds is a whitelist where maps are allowed to work
blacklisted-worlds:	# The worlds where minimaps are disabled/enabled.
- 'world_name_here'	
map-ids: []		# This is for Cartographer to save the map ids it has used
tps-threshold: 16	# Cartographer will automatically pause the chunk processor if the TPS drops below an acceptable value
```

Beside the main config, there are the master configs inside `/plugins/Cartographer/configs/` These are the configs that get copied whenever a new map is created. Therefore, to edit the configs of a map you have already created, you need to go into that specific map's folder to edit the config. The master-config is the main config that is generated for every map. The rest of the configs are for individual modules that the map can use.
```YAML
#                                                                                   ,,                        
#   .g8"""bgd                    mm                                               `7MM                        
# .dP'     `M                    MM                                                 MM                        
# dM'       ` ,6"Yb.  `7Mb,od8 mmMMmm ,pW"Wq.   .P"Ybmmm `7Mb,od8 ,6"Yb. `7MMpdMAo. MMpMMMb.  .gP"Ya `7Mb,od8 
# MM         8)   MM    MM' "'   MM  6W'   `Wb :MI  I8     MM' "'8)   MM   MM   `Wb MM    MM ,M'   Yb  MM' "' 
# MM.         ,pm9MM    MM       MM  8M     M8  WmmmP"     MM     ,pm9MM   MM    M8 MM    MM 8M""""""  MM     
# `Mb.     ,'8M   MM    MM       MM  YA.   ,A9 8M          MM    8M   MM   MM   ,AP MM    MM YM.    ,  MM     
#   `"bmmmd' `Moo9^Yo..JMML.     `Mbmo`Ybmd9'   YMMMMMb  .JMML.  `Moo9^Yo. MMbmmd'.JMML  JMML.`Mbmmd'.JMML.   
#                                              6'     dP                   MM                                 
#                                              Ybmmmd'                   .JMML.                               
name: "&f&lDefault map"			# The descriptive title of the map item
lore:					# The lore of the map item, supports PlaceholderAPI
- "&f&lScale:&e %MAP_SCALE%"		# %MAP_SCALE% is a special placeholder that **only** works here
- "&7&lRight-click &7to zoom out"	
- "&7&lLeft-click &7to zoom in"		

map:
    height: 0				# The height of the map, set to 0 for infinite rendering
    width: 0				# The width of the map, set to 0 for infinite rendering
    updates: true			# Allow the map to update its colors?
    center-chunk: true			# Put the map center in the middle of a chunk when setting the center
    render-on-chunk-load: true		# Render each chunk whenever a chunk is loaded?
    zooms:
        blacklist: false		# Is the list of zooms a blacklist?
        list-of-zooms:			# List of supported zooms, note that these are NOT MapScales! These are ZoomScales
        - "SIXTY_FOURTH"		# which provide more zoom options!
        - "THIRTY_SECONDTH"		
        - "SIXTEENTH"			
        - "EIGHTH"			
        - "FOURTH"			
        - "HALF"			
        - "ONE"				# Equal to vanilla zoom of "CLOSEST"
        - "TWO"				
        - "FOUR"			
        - "EIGHT"			
        - "SIXTEEN"			# Equal to vanilla zoom of "FARTHEST"
    player-load-radius: 1056		# How far out around the player the map should load
    square-load: false			# Should they discover the area around them as a square?
    
cursor:
    enabled: true			# This is the movable cursor on the map that you can control by looking around
    type: WHITE_CROSS			# The CursorType of the cursor
    radius: 3				# The radius for how far away the cursor can be to activate certain things on the map

shading:
    default-color: "255, 0, 255"	# This is the default color of the void and un-mapped block types
    water-shading: 100			# This is how dark the water can get, depending on how deep it is
    shade-height: -1			# This is the Y level at which the map will start shading. 20 would yield a cave map
    hide-if-hidden: true		# Hide the areas of the cave map if it is not exposed on the top
    show-highest: true			# Show the highest blocks if the area on the map are not exposed

misc:
    show-player: true			# Whether or not to show the player's icon
    force-overlay: false		# Whether or not to restrict their ability to change their current overlay
    discover-range: 1448		# The discover range for each player. They can only see chunks they have found
    static-colors: false		# Whether or not the map colors remain static when zoomed out

module:
    waypoints: true			# Easy to use waypoints with high quality GUI
    radar: true				# Simple radar for monsters, players, and animals
    display: true			# Module to display text on the map, including support for custom fonts, colors, and placeholders
    kingdoms: true			# Kingdoms+ integration
    factionsuuid: true			# FactionsUUID integration
    towny: true				# Partial Towny integration
    worldguard: true			# Partial WG integration
    citizens: true			# Citizens integration, features GUI management per NPC
    quests: true			# Quests integration, highlight objectives and tasks
    worldborder: false			# Vanilla worldborder integration, use only if you really want to.
    playerheads: true			# Allows players to view their heads on the map.
    cursor: true			# View static cursors on the map
    beacon: true			# Dynamic pulsing beacons for cool things like drop crates and loot spawns
    markers: true			# Easy way to manage cursors with commands
    griefprevention: true		# GriefPrevention integration
    shaders: true			# Easy way to manage territory shading with commands
    mythicmobs: false			# Mythic mobs integration, use at your own risk!

presets:				# This is a list of presets that you want to use. They are also stackable
- 1.11.2.yml				# This is the default preset. The presets get applied from top to bottom.
```