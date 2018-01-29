# Developer Integration
Cartographer comes with a huge API that allows developers to add their own addons easily!
You can manipulate the map in a variety of ways, namely:
* Adding cursors( relative to the map or a location )
* Adding text on the map with custom font if desired
* Shading certain parts of the map for things like land claiming
* Drawing pixels independently of the player's location or zoom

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
        // Register MapShader
        map.registerShader( null ); // Place your map shader here
}
```
You only have to load it once per map, and it will get unloaded automatically when the map is disabled.
## Map Shaders
Map shaders are an important part especially when highlighting enemy territory or changing the colors of certain locations on the map. Any changes made by map shaders are visible by everyone, and map shaders are only called whenever a new location has to be rendered, so it's ok to perform slightly heavy operations here.
```Java
public class TerritoryShader implements MapShader {
	@Override
	public Color shadeLocation( Location location, Color color ) {
		// Get your claim object here
		Object claim = null;
		// Get the color of the claim
		Color claimColor = null;
		
		int integerBetweenZeroAndOneHundred = 50;
		return ColorMixer.blend( color, claimColor, integerBetweenZeroAndOneHundred );
	}
}
```
All MapShaders take in a location, and a color. The color is what the location is normally supposed to look like, but you can blend it with a different color if you want to. The example above highlights claims based on the claim color. If you don't want to change a particular location, just return the color that is provided in the arguments.
## Cursor Selectors
Cursor selectors simply display cursors based on a Location object. Here is an example:
```Java
public class TeamCursorSelector implements CursorSelector {
	@Override
	public List< RealWorldCursor > getCursors( Player player ) {
		List< RealWorldCursor > cursors = new ArrayList< RealWorldCursor >();
		
		// Add all teammates to the list of cursors
		Location cursorLoc = null;
		Type type = FailSafe.getEnum( Type.class, "WHITE_POINTER" );
		boolean highlighted = false;
		RealWorldCursor cursor = new RealWorldCursor( cursorLoc, type, !highlighted );
		
		cursors.add( cursor );
		return cursors;
	}
}
```
Cursor selectors should not contain any heavy code, nor should you add to many cursors otherwise the client could crash.