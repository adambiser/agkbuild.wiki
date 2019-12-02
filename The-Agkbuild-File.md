# The Agkbuild File

The agkbuild file controls every aspect of how a project is built and
exported.

The AgkBuild class is used to set up one or more releases and the
agkbuild file can have multiple AgkBuild instances. The file is executed
as a Python script within agkbuild.py, so don't do anything dangerous
and don't trust agkbuild files you receive from others.

Each release will be built in a separate output folder within a folder
called 'release' within the project's folder. If the 'release' folder
does not exist, it will be created.

# Agkbuild File Structure

A minimal agkbuild file looks like this:

```
AgkBuild(project_file='MyProject.agk',
         platforms=WINDOWS)
```

The `project_file` and `platforms` parameters are the only ones
required. This example will compile the MyProject.agk project and create
a Windows release for it.

Releasing the same build for multiple platforms can be done by setting
the desired flags for the `platforms` value.

```
platforms=WINDOWS_86_64 | GOOGLE_APK
```

| Platform Flags  | Description                                                                                             |
|:----------------|:--------------------------------------------------------------------------------------------------------|
| `WINDOWS_86`    | Build for 32-bit Windows.                                                                               |
| `WINDOWS_64`    | Build for 64-bit Windows.                                                                               |
| `WINDOWS_86_64` | Build both 32- and 64-bit Windows in the same release folder.                                           |
| `LINUX_86`      | Build for 32-bit Linux.                                                                                 |
| `LINUX_64`      | Build for 64-bit Linux.                                                                                 |
| `LINUX_86_64`   | Build both 32- and 64-bit Linux in the same release folder.                                             |
| `GOOGLE_APK`    | Build Android app that uses Google Play Services or ARCore.                                             |
| `AMAZON_APK`    | Build Android app that uses Amazon IAP.                                                                 |
| `OUYA_APK`      | Build Android app that uses OUYA SDK or one with a minimal footprint (no Facebook, Ads, Firebase, etc). |
| `HTML5`         | Build the HTML5 release.                                                                                |




Executable naming follows AppGameKit's naming convention. On Linux, the
executable always has a suffix on '32' or '64' to indicate which
architecture it is for. On Windows, the executable does not have a
suffix unless building `WINDOWS_86_64`. In this case, the 64-bit executable will 
have a suffix of '64'.

## Release Naming

Release folders are named using this format:

```
project_name[_version]_platform[_release_name]
```

By default, `project_name` is set to the base file name of the project
file without the extension. This is also used as the executable file
name.

If you want to change the executable file name, such as for a Demo
release, set the `project_name` parameter in your AgkBuild call to the
full name.
```
project_name="MyGameDemo"
```

If you only want to change the release folder name while
keeping the executable name the same, set `release_name`, ie: 
```
release_name="Steam"
```

### Version
 
If you want AgkBuild to recognize what version of the game is being
built, add a `VERSION` constant to your `main.agc` file. The
`MAJOR.MINOR[.PATCH]` version scheme is preferred.

```
#constant VERSION "1.0"
```

There is no way of setting the game version in the AgkBuild call.

## Include File Swapping

AppGameKit does not have conditional compilation or build targets that
allow one to easily include or exclude chunks of code from compilation.
One way to compensate for this is to set up two .agc code files, one
with the actual functionality and one with empty functions to replace
the functionality for releases where it isn't needed.

This is done using the `include_tags` parameter, which accepts a
dictionary where the key is the include tag name and the value is the
path of the include file relative to the project file. Both #include and
#insert can be used.

For example, a Steam release might have a function called
"GiveAchievement" and it is stored in a file called "steam.agc" which is
\#included in main.agc. This function isn't needed in the non-Steam
version, but commenting out `#include "steam.agc"` will result in errors
because the GiveAchievement is now missing. Let's create another code
file called "nonsteam.agc" which contains an empty function called
GiveAchievement. Swapping between these two #includes will give you each
version of the game.

To use agkbuild to swap between these two #include files, set up an
include_tag in your main.agc file like so:

```
#include "nonsteam.agc" // @@steam
```
This sets up an include tag named "steam" that agkbuild will replaced
with whatever file path is sent via the `include_tags` parameter.

The AgkBuild call must contain an include_tag value for all include tags
within your main.agc file.

## Including Additional Files

By default, the game executable, the media folder, the "icon.ico" file
(if available, Linux and Windows only), and the Plugins folder (if
available) are copied to the release folder. To include additional
files, use the `include_files` parameter. This parameter accepts a list
of tuples in which the first item of each tuple is the path to the
source file relative to the project file and the second item is the
folder in which it will be placed relative to the output folder. The
source file can contain glob wildcards.

## Excluding Media Files

To exclude files from the output folder's "media" folder, such as to
exclude demo files from the full version release and full version files
from the demo release, use the `exclude_media` parameter. This parameter
accepts a list of file paths relative to the "media" folder. Wildcards
are not allowed.

## Android APK Export Settings

Agkbuild uses the project's APK export settings by default, but you can
also change the settings with your AgkBuild call.

| Parameter Name             | Description                                                                                                                                                                                                                                                                                                                                                                        |
|:---------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `apk_app_name`             | APK app name.  A-Z, 0-9, spaces or underscore allowed.  Defaults to the `project_name` value if set.                                                                                                                                                                                                                                                                               |
| `apk_package_name`         | APK package name.  "A-Z . and underscore only, should be in the format com.mycompany.my_app                                                                                                                                                                                                                                                                                        |
| `apk_app_icon_path`        | Path to the app icon.  Must be a PNG file.  Should be at least 192x192 and can contain transparency.                                                                                                                                                                                                                                                                               |
| `apk_notif_icon_path`      | Path to the notification icon.  Used in the Android notification bar if you display local or push notifications.  Must be a PNG file.  Should be at least 96x96 and be all white with the shape defined by the alpha channel.                                                                                                                                                      |
| `apk_ouya_icon_path`       | Path to the OUYA icon.  Must be a PNG file.  Must be 732x412.                                                                                                                                                                                                                                                                                                                      |
| `apk_orientation`          | Orientation of the application.<br>Valid values:<ul><li>ORIENTATION_LANDSCAPE</li><li>ORIENTATION_PORTRAIT</li><li>ORIENTATION_ALL</li></ul>                                                                                                                                                                                                                                       |
| `apk_sdk_version`          | The minimum Android SDK for this build.  Only applies to Google and Amazon export. For maximum compatibility, use 4.1. If you choose 6.0 (API 23) or above then you must use the RequestPermission command to request any required permissions before using certain commands.<br>Valid values: "4.1", "4.2", "4.3", "4.4", "5.0", "5.1", "6.0", "7.0", "7.1", "8.0", "8.1", "9.0". |
| `apk_arcore`               | Sets whether your app uses or requires ARCore to be installed on the user's device. Requiring ARCore will limit your app to Android 7.0 or above.  Valid values:<ul><li>ARCORE_NONE</li><li>ARCORE_OPTIONAL</li><li>ARCORE_REQUIRED</li></ul>                                                                                                                                      |
| `apk_permission_flags`     | Sets the permission flags for your app.  See [Android Permission Flags](#android-permission-flags) below.                                                                                                                                                                                                                                                                          |
| `apk_admob_app_id`         | The AdMob App ID for this app.  This can be found in the apps page of your AdMob account and should look like "ca-app-pub-3940256099942544~3347511713".  App IDs have the ~ character whereas ad IDs have a forward slash.                                                                                                                                                         |
| `apk_play_app_id`          | The 12 digit application ID assigned by Google Game Services to your app                                                                                                                                                                                                                                                                                                           |
| `apk_firebase_config_path` | Path to your Firebase config file.  The google-services.json file that you downloaded when setting up your Firebase project, this is different for every app.                                                                                                                                                                                                                      |
| `snapchat_client_id`       | The SnapChat client Id.                                                                                                                                                                                                                                                                                                                                                            |
| `apk_url_scheme`           | The URL scheme that can be used to open your app from a browser link, e.g. a URL scheme of "myapp" would allow links to `myapp://sometext` to open your app with "sometext" being available to your app through GetURLSchemeText().                                                                                                                                                |
| `apk_deep_link`            | The deep link that can be used to open your app from a browser link, e.g. a deep link of `https://www.appgamekit.com/app/` would allow all links beginning with those characters to open your app with the entire being available to your app through GetURLSchemeText().                                                                                                          |
| `apk_keystore_path`        | The path to your keystore file.  Used to sign your app.                                                                                                                                                                                                                                                                                                                            |
| `apk_keystore_password`    | The keystore password used when the keystore file was generated.  Must be set if the keystore file is set in the project or via parameter.                                                                                                                                                                                                                                         |
| `apk_version_name`         | A version number string, e.g. 1.0.1                                                                                                                                                                                                                                                                                                                                                |
| `apk_version_number`       | Must be an integer and must be higher that any number submitted to the store.                                                                                                                                                                                                                                                                                                      |
| `apk_alias`                | The name of the alias used when the keystore file was generated.                                                                                                                                                                                                                                                                                                                   |
| `apk_alias_password`       | The alias password used when the keystore file was generated.  Must be set if the alias name is set in the project or via parameter.                                                                                                                                                                                                                                               |

### Android Permission Flags

| Flag Name                             | Description                                                                                 |
|:--------------------------------------|:--------------------------------------------------------------------------------------------|
| `AGK_ANDROID_PERMISSION_WRITE`        | Used for camera capture images, shared variables, and "raw:" file access.                   |
| `AGK_ANDROID_PERMISSION_INTERNET`     | Used for network or internet access.                                                        |
| `AGK_ANDROID_PERMISSION_WAKE`         | Used to prevent the device from sleeping.                                                   |
| `AGK_ANDROID_PERMISSION_VIBRATE`      | Used to allow vibration of the device.                                                      |
| `AGK_ANDROID_PERMISSION_GPS`          | Used by the GPS commands for exact location.                                                |
| `AGK_ANDROID_PERMISSION_IAP`          | Used by the In App Purchase commands.                                                       |
| `AGK_ANDROID_PERMISSION_EXPANSION`    | Adds the Get Accounts and Google Licensing permissions used by the expansion file commands. |
| `AGK_ANDROID_PERMISSION_RECORD_AUDIO` | Used to allow recording from the microphone when recording the screen.                      |
| `AGK_ANDROID_PERMISSION_LOCATION`     | Used by the GPS commands for rough location                                                 |
| `AGK_ANDROID_PERMISSION_PUSH`         | Used by the Push Notification command.                                                      |
| `AGK_ANDROID_PERMISSION_CAMERA`       | Used by the SetDeviceCameraToImage command.                                                 |

## HTML5 Export Settings

Agkbuild uses the project's HTML5 export settings by default, but you
can also change the settings with your AgkBuild call.

| Parameter Name         | Description                                                                                                                                                                                                                |
|:-----------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `html5_commands_used`  | Setting to HTML5_COMMANDS_2D_ONLY will reduce the file size which will improve loading times, but all 3D commands will be disabled. Valid values:<ul><li>HTML5_COMMANDS_2D_ONLY</li><li>HTML5_COMMANDS_2D_AND_3D</li></ul> |
| `html5_dynamic_memory` | Setting to True will Disables some optimizations, but allows your app to use more than 256MB of RAM.                                                                                                                       |

## Packaging Release Folders

AgkBuild offers several ways to package release folders using parameters.

Use `nsis_info` to create NSIS installers for Windows releases.

Use `debian_info` to create Debian packages for Linux releases.

Use `archive` to create ZIP files for non-Android releases.
