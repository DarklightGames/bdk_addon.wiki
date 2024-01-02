# Motivation

The primary motivation behind the BDK (Blender Development Kit) is to provide level artists a stable, feature-rich alternative to the Unreal SDK for creating maps for Darkest Hour: Europe '44-'45. There were two overarching reasons for doing so:

* The Unreal SDK is woefully unstable, having fallen victim to the deficiencies in it's initial construction and [software rot](https://en.wikipedia.org/wiki/Software_rot) that made the program almost unusable as a creative tool on modern machines.
* A complete lack of higher-order procedural tools meant that every aspect of a level must be painstaking and laboriously hand-crafted (i.e., instead of defining a road as a spline, roads need to be hand-painted and hand-sculpted).

# How It Works

The BDK  consists of two key parts: BDK Blender & the BDK Add-on.

## BDK Blender

BDK Blender is a custom [fork](https://en.wikipedia.org/wiki/Fork_(software_development)) of [Blender](https://www.blender.org/), the popular free & open-source 3D creation suite. In practical terms, it is simply a build of Blender with some additional functionality bolted on that enables functionality that would otherwise be impractical or too inefficient otherwise (e.g., fast terrain heightmap querying, projectors etc.).

Note that, for now, BDK Blender is simply forked mostly on the latest development build of Blender, so it may be unstable in some respects. Once the BDK project matures, a more stable forking strategy will be adhered to.

## BDK Add-on

The BDK add-on is the Blender add-on that provides virtually all of the BDK functionality. It can be installed into Blender like any other add-on.