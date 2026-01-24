# WIP guide!

Although it is better to start a level from scratch using the BDK, it can still be used to edit existing maps, albeit in a more roundabout way.

An important thing to know is that all maps are _technically_ Unreal packages. This means that in order to get access to its internal data, it needs to be "built" like any other package. This internal package is known as the "myLevel" package.

For example, when importing the terrain, the BDK needs to fetch the heightmap data. This heightmap is stored within the myLevel package. Therefore, you need to technically work "inside" the package.

When you go to copy and paste the terrain from the SDK to Blender, it needs to be able to find this data.

For Darkest Hour, maps are excluded from the initial build process to avoid building packages the user is not likely to use. This is done by excluding all `*.rom` files in the **Rules** of the repository.
