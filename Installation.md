This page will guide you through the basic setup steps in order to start using the BDK.

# Prerequisites
* Windows 10+ or Linux
* Blender 4.5+

# Instructions

## Install Extensions

1. Run the a compatible version of Blender.
2. Open the `Preferences` dialog by navigating to `Edit` > `Preferences...` or press <kbd>Ctrl</kbd>+<kbd>,</kbd>.
3. Navigate to the `Get Extensions` tab.
4. Search for the `Unreal PSK/PSA (.psk/psa)` extension and install it.

### Installing the Unreal BDK Add-on
There are two ways to install the BDK add-on, but since the add-on is still in an alpha development state, it is recommended to install it via a local Git repository. This is because the program is receiving frequent bug fixes and new features.

#### Option 1: Install from Git repository (Recommended)
1. Open a new `Command Prompt` in Administrator Mode and execute the following:

```
git clone https://github.com/DarklightGames/bdk_addon.git C:\dev\bdk\repositories\bdk_addon
mkdir C:\dev\bdk\addons
cd C:\dev\bdk\addons
mklink /D bdk_addon C:\dev\bdk\repositories\bdk_addon\bdk_addon
```

```bash
git clone https://github.com/DarklightGames/bdk_addon.git ~/bdk/repositories/bdk_addon
mkdir ~/bdk/addons
ln -s ~/bdk/repositories/bdk_addon/bdk_addon/ ~/bdk/addons/bdk_addon
```

2. In the BDK, in the `Get Extensions` tab, click the `Repositories` button in the top right.
3. Press the `+` button and select `Add Local Repository`.
4. For the `Name`, enter `BDK` (optional).
4. Check the `Custom Directory` checkbox and input the path to the `addons` folder (e.g., `C:\dev\bdk\addons` on Windows)
5. Click `Create`.
6. Navigate to the `Add-ons` tab.
7. Locate the `Unreal BDK` add-on in the list and check the checkbox to enable the add-on.

Now, when you want to get the latest development version of the add-on, you can simply do a `git pull` on the repository.

After this, to update the add-on while running Blender, you can run the `Reload Scripts` operator. Alternatively, the next time you launch Blender, the latest add-on will be loaded.

#### Option 2: Install from Disk (Not Recommended)
1. Download the latest add-on archive (i.e., `bdk_addon-<...>.zip`) from the [latest release](https://github.com/DarklightGames/bdk_addon/releases/latest).
2. Click the `v` icon in the top right of the `Get Extensions` tab and select `Install from Disk...`.
3. Navigate to and select the add-on archive that you just downloaded and press `Install from Disk`.

# Next Steps

Now that the required add-ons are installed, the next step is to turn your game's assets into assets usable by Blender.

You can learn about how to do that at the [[Repository Management]] guide.