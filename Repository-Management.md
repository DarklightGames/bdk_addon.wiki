In order to use your game's assets within the BDK (Blender), the assets must be converted to an asset library.

The repository management tools in the add-on's preferences give you the ability to automatically create these assets and keep them up to date.

# Create a Repository
1. Navigate to the `Add-ons` tab in the `Preferences` dialog.
2. Locate the `Unreal BDK` addon and press the `>` arrow to expand the add-ons preferences.
3. In the `Repositories` section, press the `+` button and select `Create Repository`.
4. Press the folder button next to `Game Directory` and navigate to the root directory of your Unreal 1 or 2 games (i.e., the parent folder of the game's `System` folder).
5. If you are creating a repository for a mod (e.g., a total conversion mod like Darkest Hour: Europe '44-'45), input the name of the mod folder under `Mod`. (i.e., `DarkestHourDev`, `MareNostrum`).

# Repository Rules
Some packages can be excluded from the asset building process. For example, map packages, audio packages etc. You can exclude these packages using "rules".

A game may already be configured with pre-existing rules based on a default configuration file in the root directory (`bdk-default.json`).

## Example 1: Excluding packages based on extension
For this example, we want to 

1. Click the `+` button next to the rule list.
2. Under `Type`, select `Exclude`.
3. Under `Pattern`, enter `*.rom`. (Note that the pattern matching rules are those used in [fnmatch](https://docs.python.org/3/library/fnmatch.html)).
4. Click `OK`.

# Build Assets

Building the assets is the final step to getting your game's assets into the BDK (Blender). Building assets can be done 

1. Navigate to the `Unreal BDK` add-on preferences.
2. Select the repository for which you want to build assets.
3. Press the `Scan` button.
4. Press the `Build Assets` button.

Note that this process can take quite a while depending on the number and size of the packages that need to be built.