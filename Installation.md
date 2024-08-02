This page will guide you through the basic setup steps in order to start using the BDK.

# Prerequisites
* Windows 10 or higher

# Instructions

## Install BDK.

The BDK requires a custom fork of Blender in order to use all of its functionality. Note that the BDK will not conflict with other Blender installs you might already have installed.

1. Download the BDK installer from the [latest release](https://github.com/DarklightGames/bdk_addon/releases/latest) (e.g., `bdk-4.2-git20240802.e2c36c31e6d1-windows64.msi`)
2. Run the installer program to install the BDK.

If you need to upgrade the BDK at a later date, you can simply run the latest installer release and it will update the existing install.

## Install Extensions

1. Run the BDK.
2. Open the `Preferences` dialog by navigating to `Edit` > `Preferences...` or press <kbd>Ctrl</kbd>+<kbd>,</kbd>.
3. Navigate to the `Get Extensions` tab.
4. Search for the `Unreal PSK/PSA (.psk/psa)` extension and install it.


### Installing the BDK Add-on
There are two ways to install the BDK add-on. The recommended way is to install from disk using the archive found in the latest release. The other is intended for power users familiar with Git that want to be directly plugged into the latest development version.

#### Option 1: Install from Disk (Recommended)
1. Download the latest `bdk_addon-<...>.zip` from the [latest release](https://github.com/DarklightGames/bdk_addon/releases/latest).
2. Click the `v` icon in the top right of the `Get Extensions` tab and select `Install from Disk...`.
3. Navigate to and select the `bdk_addon-<...>.zip` that you just downloaded and press `Install from Disk`.

#### Option 2: Install from Git repository (Advanced users)
1. Create a new empty directory somewhere on disk (e.g. `C:\dev\bdk-extensions`).
2. Open a new `Command Prompt` and execute the following:

```
cd /D C:\dev\bdk-extensions
git clone https://github.com/DarklightGames/bdk_addon.git
```

3. In the BDK, in the `Get Extensions` tab, click the `Repositories` button in the top right.
4. Press the `+` button and select `Add Local Repository`.
5. Check the `Custom Directory` checkbox and input the directory that you made earlier.
6. Click `Create`.
6. Navigate to the `Add-ons` tab.
7. Locate the `Unreal BDK` add-on in the list and check the checkbox to enable the add-on.