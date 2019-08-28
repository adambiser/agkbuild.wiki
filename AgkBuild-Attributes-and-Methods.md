# Attributes

## project
The project object.

## release_paths
A dictionary containing the paths to each platform's release path.

## version
The project's version as determined by scanning `main.agc`.

# Methods

## def archive(self, p)

The archive method packages a platform release folder into a zip file.  The release folder is removed and the `release_paths` attribute will be updated to have the zip file path.  A single platform flag music be sent as `p`.
This method cannot be used on Android APKs.
