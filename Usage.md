First you need to create a glow object:
(You can use a builder for this)
```java
/*
 * If you specify several colors,
 * you will also need to pass the main plugin class to the builder,
 * the animation refresh time in ticks, and,
 * optionally, whether the animation should be performed asynchronously
 */
Glow glow = Glow.builder()
                .animatedColor(ChatColor.GREEN)
                .name("test")
                .build();
```

You can add entity to glow object holders,
to make this entity glow with glow object colors.
The glow of the entity will be seen by all viewers
which the glow object contains:
```java
glow.addHolders(entity);
```

To remove the glow of an entity,
you can remove it from the glow object holders.
The entity's glow will disappear for all viewers of the glow object:
```java
glow.removeHolders(entity);
```

You can add a viewer to the glow object so that he immediately sees the glow on all holders of the glow object:
```java
glow.display(player);
```

When the viewer is removed from the glow object,
all holders of the glow object will
no longer glow for removed viewer:
```java
glow.hideFrom(player);
```