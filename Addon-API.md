# Addon API
Insights has an API to support arbitrary plugins for region limiting. An addon must extend upon the following interface:

## Main
```java
public interface InsightsAddon {
    String getPluginName();
    String getAreaName();
    String getVersion();
    Optional<Region> getRegion(Location location);
}
```
`String getPluginName()` is basically the plugin name which this addon will take care of, Insights will use this to check on load whether the plugin is enabled and will load the addon if so.
<br>
`String getAreaName()` is the name for the area defined by the addon. This could for example be an island, claim, plot, etc.
<br>
`String getVersion()` The version of the addon.
<br>
`Optional<Region> getRegion(Location location)` This is the interesting stuff. Insights expects an optional region here, empty iff there is no such region at the given location, or a `Region` interface if an area exists at given location. We will discuss the `Region` interface below.

## Regions
A region is any volume defined by the following interface:
```java
public interface Region {
    String getAddon();
    String getKey();
    List<ChunkPart> toChunkParts();
}
```
`String getAddon()` Must be the same as `getPluginName()` defined in `InsightsAddon`.
<br>
`String getKey()` Must be an unique key per region (ie unique per claim, island, plot, ...), such that Insights can associate this key to a Region. This value is used internally in Insights, to store caches.
<br>
`List<ChunkPart> toChunkParts()` Is where the interesting stuff happens. This is used when Insights will actually scan the region, and defined per ChunkPart 1. The chunk Insights will scan, and 2. A bounding box within the chunk Insighs will scan. Luckily for you, if the addon only needs to support `Cuboid`s, or a list of `Cuboid`s, you won't need to worry about implementing this yourself.

Insights provides two handy classes for handling cuboid systems (`toChunkParts()` has been implemented for you): [SimpleCuboidRegion](https://github.com/InsightsPlugin/Insights/blob/master/Insights-API/src/main/java/dev/frankheijden/insights/api/addons/SimpleCuboidRegion.java) which defines a single cuboid region space, and [SimpleMultiCuboidRegion](https://github.com/InsightsPlugin/Insights/blob/master/Insights-API/src/main/java/dev/frankheijden/insights/api/addons/SimpleMultiCuboidRegion.java) which defines a list of cuboid region spaces. 

## Examples
Many examples of Addons can be found on the organisation page of [InsightsPlugin](https://github.com/InsightsPlugin).