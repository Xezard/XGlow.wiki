To work with already existing glow objects, you can use the GlowsManager. 

With it, you can get a glow object by entity:
```java
GlowsManager.getInstance().getGlowByEntity(Entity entity);
```

Remove entity from all glow objects:
```java
GlowsManager.getInstance().removeGlowFrom(Entity entity);
```

Remove observer from all glow objects:
```java
GlowsManager.getInstance().removeViewer(Player viewer);
```

And also clear and get the entire list of generated glow objects:
```java
GlowsManager.getInstance().clear();
GlowsManager.getInstance().getGlows();
```