# Where do I even start?
Once you install Cartographer on your server, choose a nice place to set the center of a map, and type in `/setmapcenter <id>` where `<id>` is the id of a new map that you choose. Then, get out a map and you're all set to go! This is the easiest way to set up a minimap on your server, and you can create multiple maps by using the `/setmapcenter` command wherever you want.
# Great, so what's next?
## The config
Cartographer has one main config located at `/plugins/Cartographer/config.yml` which holds the global options for configuration.
```YAML
# Cartographer config	
config-version: 1.0	
map-load-speed: 5	# The amount of chunks per tick which are processed. Lowering this may increase CPU usage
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

Beside the main config, there are the master configs inside `/plugins/Cartographer/configs/`