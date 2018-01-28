# Developer Integration
Cartographer comes with a huge API that allows developers to add their own addons easily!

## Modules
What you'll want to do first is creating a Module. Here's what a blank module looks like.
```Java
public class DemoModule extends Module {

	@Override
	public void load( BorderedMap map, File dataFolder ) {

	}

	@Override
	public void unload() {
		
	}
}
```
You can register it easily with any map through the MapManager.
```Java
Module module;
for ( BorderedMap map : MapManager.getInstance().getBorderedMaps() ) {
	map.loadModule( "module id", module );
}
```
You only have to load it once per map, and it will get unloaded automatically when the map is disabled.