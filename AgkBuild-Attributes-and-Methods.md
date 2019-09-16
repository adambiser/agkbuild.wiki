# Attributes

## project
The project object.

## release_paths
A dictionary containing the paths to each platform's release path.

## version
The project's version as determined by scanning `main.agc`.

# Methods

## archive

Creates a zip archive of the release folder for each given platform flag.
The release folder will be removed and the `release_path` for the platform will be set to the created zip file.

This method cannot be used for `GOOGLE_APK`, `AMAZON_APK`, or `OUYA_APK`.

    :param platforms: The platform flags.

## create_debian_package

Creates a Debian package using the files in a platform's release folder.
By default, the release folder is not removed during this process.

By default, the game will be installed to /usr/<usr_subfolder>/<package_name> where usr_subfolder defaults to "games".

Valid platform flags are `LINUX_86` and `LINUX_64`.

For information on the fields within the package control file, see:
https://www.debian.org/doc/debian-policy/ch-controlfields.html

For information on the fields within the package .desktop file, see:
https://specifications.freedesktop.org/desktop-entry-spec/desktop-entry-spec-latest.html#recognized-keys

This process uses Windows Packager.
https://windowspackager.org/

    :param platforms: The platform flags.
    :param email_name: The email name for the package control file.
    :param email_address: The email address for the package control file.
    :param short_description: The short description for the package control file.  Must be less than 80 characters.
    :param long_description: The long description for the package control file.
    :param application_icon: The application icon.  Must be a PNG that is a square power of 2, preferably 256x256.
    :param usr_subfolder: The folder within the `usr` folder where your game is installed.  Defaults to "games".
    :param package_name: The package name.  Defaults to project name converted to lower-case with invalid
        characters removed.  Package names must consist only of lower case letters (a-z), digits (0-9), plus (+) and
        minus (-) signs, and periods (.).  They must be at least two characters long and must start with an
        alphanumeric character.
    :param homepage: The homepage for the package control file.  Defaults to None.
    :param section: The application area into which the package is classified for the package control file.
        Defaults to "games".
    :param generic_name: A very general name describing what the program is, ie Firefox is a "Web Browser".
        This is used in the package .desktop file.  Defaults to "Game".
    :param comment: A comment which can/will be used as a tooltip.  This is used in the package .desktop file.
        Defaults to "A game created with AppGameKit."
    :param categories: The categories in which this entry should be shown.  This is used in the package .desktop
        file.  Defaults to ("Game",)
    :param remove_release_folder: When True, the release folder will be removed after the Debian package is created.

## create_linux_setup_script

Creates a bash script file in the release folder that installs dependencies and sets the executable flag for the game application.
        
Valid platform flags are: `LINUX_86`, `LINUX_64`, and `LINUX_86_64`.

    :param platforms: Platform flags.
    :param script_name: The script file name.  Defaults to "setup.sh".

## create_nsis_installer

Creates a Windows installer from the release folder for the given platforms.
By default, the release folder is not removed during this process.

Valid platform flags are `WINDOWS_86`, `WINDOWS_64`, and `WINDOWS_86_64`.
`WINDOWS_86_64` will create an installer that extracts either the 32- or 64-bit executable depending on the
installation operating system.

This process uses NSIS (Nullsoft Scriptable Install System).
https://nsis.sourceforge.io/Main_Page

    :param platforms: The platform flags.
    :param developer_name: The developer name.
    :param homepage: Shown in the "Add or Remove Programs" information.
    :param project_guid: Used when storing the uninstall information in the Windows Registry.
        This value should **NEVER** change during the lifetime of the project.
        When not given, "${DEVELOPER_NAME} ${PROJECT_NAME}" is used.
    :param defines: A list of defines to include in the script.  When a list item is a string, the line will look
        like `!define NAME`.  When the list item is a tuple of two strings, the line will look like
        `!define NAME "VALUE"`.
    :param inline_template: When False (the default), the agkbuild.nsi file is added using `!include`.  When True,
        the file is added inline at the bottom of the generated script file.
    :param remove_release_folder: When True, the release folder will be removed after the NSIS installer is created.
