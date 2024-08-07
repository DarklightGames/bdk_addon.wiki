# Build Order

In contrast to UnrealEd, the BDK allows fine-grained control over the BSP brush build order in a way that's easy to modify and reason about.

The brush build order is determined by the the scene hierarchy as it appears in the Outliner, evaluated from the top down. A notable exception to this rule is that sibling objects (i.e., objects within the same collection and same "scene depth") are evaluated in an unpredictable order.

As a result, the most effective way to control the build order is through the use of collections, as these can be easily re-ordered and grouped together in logical ways. As an added benefit, keeping brushes in logically grouped collections makes them easier to work with.

## Asset Instances

Asset instances are treated as normal collections, and any brushes within them will be included in the BSP build.

This is a powerful feature that allows you to combine multiple brushes (and other actors such as static meshes) into reusable instances. For example, you may have a door asset that contains the door's subtraction brush and a static mesh of the door-frame together as one.

Keep in mind that faces created by brushes within asset instances will be marked as "read-only" and will not be editable through the BSP surface editing operators.

## Build Order Property

When copying brushes from the BDK to UnrealEd, the brush order is preserved and appended to the end of the brush list in the map.

When copying brushes from UnrealEd to the BDK, the `Build Order` property (found in the `Brush` > `Advanced` panel) is used to preserve the original brush order from the T3D contents. This is necessary because objects within Blender collections are stored unpredictably. Generally, you should not edit or use this property for new maps; it's only for matching the build order of the imported map.