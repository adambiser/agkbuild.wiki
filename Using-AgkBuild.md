# Using AgkBuild

The syntax of the agkbuild script is 

`agkbuild.py` *agkbuildfile*

AgkBuild executes the given agkbuild file as a Python script. Each
AgkBuild call within the agkbuild file creates one or more releases of
the AppGameKit project.

AgkBuild creates a `release` folder in the AppGameKit project folder and
each release built by an AgkBuild call will be created in its own
subfolder of the `release` folder.

For information on how to set up an agkbuild file, see
[[The Agkbuild File]].
