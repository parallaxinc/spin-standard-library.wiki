The following describes a strategy for working with structured libraries that is backward-compatible and portable across platforms.
Requirements
The desired syntax should be as follows.
   shortname    : "full/path/to/file.spin"
Path Separator
Spin should use the fairly standard forward-slash character ('/') as a path separator.
File Extension
This section has been updated!

OpenSpin should assume .spin if no extension is given, but should attempt to compile any passed file as a Spin file, even if an alternate extension is given. This will allow the creation of new file extensions for known Spin file formats used in the LameStation SDK (like gfx, song, sample, map, etc.). Currently openspin forbids alternative file extensions.
Either the previous behavior, or we should disallow file extensions being passed in OBJ inclusions. The two behaviors are incongruous with each other.
Subdirectories Only
Included objects must exist in a subdirectory of the current workspace or library path. This will allow the zip archiver to always cleanly package an archive with directories without modifying the OBJ blocks.
Absolute paths should not be allowed in OBJ declarations. Absolute library paths can be passed with the "-L" command-line option. Invalid paths should be rejected by the compiler.
Valid paths:
"LameGFX.spin"
"media/sprites/player.spin"
"media/tilemaps/techfortress/levelmap.spin"
Invalid paths:
"../../../ThatOneObject.spin"
"/usr/lib/HostObject.spin"
"../include/../../CrazyDestination.spin"
Library Paths, NOT Search Paths
OpenSpin should not recursively search directories for a named Spin file. Recursive search is very likely to result in collisions in projects that have a regular form.
For example, in CoolGame.spin, two different sets of level assets have a similar structure and recursive directory search would have undefined results.
    level1    : "media/tilemaps/techfortress/levelmap.spin"
    tilemap1  : "media/tilemaps/techfortress/tilemap.spin"
 
    level2    : "media/tilemaps/countryside/levelmap.spin"
    tilemap2  : "media/tilemaps/countryside/tilemap.spin"
OpenSpin does not currently support recursive search, and this should not be changed.
Order of Inclusion
When compiling a file, OpenSpin should search the workspace of the object currently being compiled, then included library paths in order of inclusion, no matter where the current objects lives on the hierarchy of the top-level object.
This means that when tools/spin/ScreenCapture.spin looks to include a FullDuplexSerial.spin object, it will look in /tools/spin/ first, then locations path with "-L" only. This ensures that object inclusion does not create problems with multiple versions of the same file being found in the project.
Let's take an example Object1, which includes Object2, which in turn includes Object3.
Object1 -> Object2 -> Object3
Object1 will search for Object2 in the following places.
Object1 workspace
First library path
Second library path
etc...
Object2 will search for Object3 in the following places.
Object2 workspace
First library path
Second library path
etc...
Each included object has its own workspace so that multi-object libraries may be cleanly included without worrying about colliding with the parent object's workspace.
Example
We will assume "/" to be the root of the LameStation SDK.
Here is the OBJ block of your typical complete LameStation game, as featured within the SDK itself. We'll call it CoolGame.spin, and it lives in /games/CoolGame/. So let's change to that directory and view the OBJ block in that file.
OBJ 
    title     : "Title.spin"
    intro     : "Intro.spin"
    world     : "World.spin"
    battle    : "Battle.spin"

    lcd       : "LameLCD.spin"
    gfx       : "LameGFX.spin"
    audio     : "LameAudio.spin"
    music     : "LameMusic.spin"
    ctrl      : "LameControl.spin"
 
    level1    : "media/tilemaps/techfortress/levelmap.spin"
    tilemap1  : "media/tilemaps/techfortress/tilemap.spin"
 
    level2    : "media/tilemaps/countryside/levelmap.spin"
    tilemap2  : "media/tilemaps/countryside/tilemap.spin"
 
    cap       : "tools/spin/ScreenCapture.spin"
Let's break these objects down.
title, intro, world, battle: These first four are components of the game, handling different game scenes, and live in the project workspace, /games/CoolGame/.
lcd, gfx, audio, music, ctrl: These are core LameStation libraries and live in /.
level1, tilemap1: these are level assets found in the media repository, at /media/tilemaps/techfortress/.
level2, tilemap2: these are different level assets, at /media/tilemaps/countryside/.
cap: a screen capture utility object, that lives in /tools/spin/.
We, generic developers, will change to the directory and compile this object with the following command.
$ cd /games/CoolGame/
$ openspin -L/ CoolGame.spin
The LameStation core libraries all include a pinout file, /Pinout.spin.
OBJ
    pin: "Pinout.spin"
CoolGame.spin includes a screen capture tool, /tools/spin/ScreenCapture.spin, which depends on a serial library in its directory.
OBJ
    serial: "FullDuplexSerial"
This will result in the following.
CoolGame.spin will include Title.spin, Intro.spin, World.spin, and Battle.spin in the CoolGame.spin workspace.
CoolGame.spin will include LameLCD.spin, LameGFX.spin, LameAudio.spin, LameMusic.spin, and LameControl.spin in the root of the project (passed as "-L/").
CoolGame.spin will include levelmap.spin and tilemap.spin in /media/tilemaps/techfortress/.
CoolGame.spin will include levelmap.spin and tilemap.spin in /media/tilemaps/countryside/.
CoolGame.spin will include ScreenCapture.spin in /tools/spin/.

ScreenCapture.spin will include FullDuplexSerial.spin in the ScreenCapture.spin child workspace.
LameLCD.spin, LameGFX.spin, LameAudio.spin, LameMusic.spin, and LameControl.spin will include Pinout.spin in their child workspaces.
And now we have a happy tree hierarchy without any file collision problems, yay!