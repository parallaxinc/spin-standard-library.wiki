The following recommends a strategy for working with structured libraries with subdirectories that is backward-compatible while being portable across platforms.

# Requirements

The desired syntax should be as follows.

    shortname    : "full/path/to/file.spin"

## Path Separator

Spin will use the dot character (`'.'`) as the path separator.


## File Extension

Passing the `.spin` file extension is still allowed, but discouraged. If the name `"object.spin"` is passed as an include, the compiler
will search first for an object named `"object.spin.spin"` and then for `"object.spin"`.

It is recommended to treat object inclusions as case-sensitive for portability.

## Subdirectories Only

Included objects must exist in a subdirectory of the current workspace or library path. This allows the clean archiving without modifying OBJ includes in source.

This will prevent the use of absolute paths and entering the parent of the library directory with `'..'`.

Library paths can be passed with the "-L" command-line option.

Valid paths:

    com.serial.terminal
    media.sprites.player
    sensor.compass.hm55.calibration

Invalid paths:

    .........ThatOneObject.spin
    .usr.lib.HostObject.spin
    ...include.......CrazyDestination.spin

## Library Paths, NOT Search Paths

OpenSpin should not recursively search directories for a named Spin file. Recursive search is very likely to result in collisions in projects that have a regular form.

For example, in CoolGame.spin, two different sets of level assets have a similar structure and recursive directory search would have undefined results.

    level1    : "media/tilemaps/techfortress/levelmap.spin"
    tilemap1  : "media/tilemaps/techfortress/tilemap.spin"
 
    level2    : "media/tilemaps/countryside/levelmap.spin"
    tilemap2  : "media/tilemaps/countryside/tilemap.spin"

OpenSpin does not currently support recursive search, and this should not be changed.

## Order of Inclusion

## Example

For the following description, we assume the following directory layout. 

    project/
    ├── data.spin
    ├── functions.spin
    ├── Project.spin
    └── resources
        ├── img1.spin
        ├── img2.spin
        └── img3.spin
    
    library1/
    └── sensor
        ├── compass.spin
        └── compass
            ├── hm55b.spin
            └── hm55b
                ├── calibration.spin
                ├── serial.spin
                └── tv.spin
    
    library2/
    ├── functions.spin
    ├── sensor.compass.spin
    ├── sensor.compass.hm55b.spin
    └── sensor.compass.hm55b.calibration.spin

    media/
    ├── img1.spin
    ├── img2.spin
    └── img3.spin

-   Inside `project/`, we have `Project.spin` as the top object we are compiling, along with some supporting objects and resources.
-   `library1/` and `library2/` are two similar sensor libraries that both contain compass objects that `Project.spin` could use.
-   `media/` is the a library, still in the compiler path, from where we copied `img[1-3].spin` into our project.

This project will be compiled with the following command line.

    $ openspin -L library1 -L library2 -L media/ Project.spin

#### `Project.spin`

`Project.spin` contains all of the following objects.

    OBJ
        compass : "sensor.compass"

### Library Order

Libraries will be searched in the order passed to the compiler.

Given the following include:

        o : "object"
        
The compiler will attempt the open the following files in order until one is found, or fail if not found:

    project/object.spin
    library1/object.spin
    library2/object.spin
    media/object.spin

### Directory Order

The following include:

        o : "object.object.object"

The compiler will attempt to open files by simultaneously truncating and walking up the directory.
It will stop if it tries to open a directory that does not exist, or the file is not found.

    object.object.object.spin
    object/object.object.spin
    object/object/object.spin

The object will be found.

Here, the object will be found.

    .
    ├── object.spin
    └── object
        ├── object.spin
        └── object
            ├── object.spin
            └── object

Here, it is found. There are no spin files in `object/object/`.

    .
    ├── object.spin
    └── object
        └── object
            └── object

Here, it is found. The object matches the name specified in the include.
    .
    └── object.object.object.spin

The object will not be found.
    
### Recursive Library 
