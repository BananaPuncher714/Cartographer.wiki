# What is a map shader?
A map shader is an object that can re-color a given location and give it a _shade_, which is where the name comes from. The map shader directly manipulates the colors on the map, NOT the map canvas.

## How do I get started?
First, you need to create a class that implements **MapShader**.

```Java
public interface MapShader {
    public abstract Color shadeLocation(Location location, Color color);
}
```

Here's where you put what you want it to do:
```Java
public class MyClass implements MapShader {
    public Color shadeLocation(Location location, Color color) {
        // Manipulate the color here
        return color;
    }
}
```