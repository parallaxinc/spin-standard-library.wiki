The following recommends a strategy for working with structured libraries with 
subdirectories that is backward-compatible with existing code and portable
across platforms.

## Syntax 

The syntax is as follows.

    shortname    : "full.path.to.file"

### Path Separator

Spin will use the dot character (`'.'`) as the path separator.

### File Extension

Passing the `.spin` file extension is allowed, but discouraged. If the name 
`"object.spin"` is passed as an include, the compiler will search first for an
object named `"object.spin.spin"` and then for `"object.spin"`.

### Case Sensitivity

It is recommended to treat object inclusions as case-sensitive for portability.

## Key Issues

### Subdirectories Only

Included objects must exist in a subdirectory of the current workspace or 
library path. This allows zip archiving without modifying OBJ includes in 
source.

The choice of path separator prevents the use of absolute paths and entering 
the parent of the library directory with `'..'`.

Valid paths:

    com.serial.terminal
    media.sprites.player
    sensor.compass.hm55.calibration

Invalid paths:

    ...newobject
    .usr.lib.include.driver
    ...include.......CrazyDestination.spin

### Library Paths, NOT Search Paths

Spin should not recursively search directories for a named Spin file. Recursive 
search is very likely to result in collisions in projects that have a regular 
form.

For example, in a hypothetical project, two different sets of level assets have 
a similar structure and a recursive search would have undefined results.

    level1    : "media/tilemaps/techfortress/levelmap.spin"
    tilemap1  : "media/tilemaps/techfortress/tilemap.spin"
 
    level2    : "media/tilemaps/countryside/levelmap.spin"
    tilemap2  : "media/tilemaps/countryside/tilemap.spin"

OpenSpin does not currently support recursive search, and this should not be 
changed.

### Included Object Scope

If included objects include other objects, these should be searched for in the directory where the object resides, and then the system paths, in that order. The path of the *including* object should not be searched, as this could lead to undefined results.

For example, say an object in `folder1` includes objects from `library1` and `library2`. If an object in `library1` includes other objects, these objects can only be found in `library1` and `library2`. It knows nothing about the context of the original including object in `folder1`.

### Library Order

Libraries will be searched in the order passed to the compiler.

Given the following include:

        o : "object"
        
The compiler will attempt the open the following files in order until one is 
found, or fail if not found:

    project/object.spin
    library1/object.spin
    library2/object.spin
    media/object.spin

### Directory Order

The following include:

        o : "object.object.object"

The compiler will attempt to open files by simultaneously truncating and 
walking up the directory.
It will stop if it tries to open a directory that does not exist, or the file 
is not found.

1.  `object.object.object.spin`
1.  `object/object.object.spin`
1.  `object/object/object.spin`

## Examples

### Nested object

Here, the object will be found.

    .
    ├── object.spin
    └── object
        ├── object.spin
        └── object
            ├── object.spin
            └── object

### Nested directories

Here, no object is found. There are no spin files in `object/object/`.

    .
    ├── object.spin
    └── object
        └── object
            └── object

### Top-level object

This object is found. The object matches the name specified in the include.

    .
    └── object.object.object.spin

The object will not be found.

### Mixed object

Here, the object is found. There *is* an `object.spin` file in `object/object/`.

    .
    ├── object.spin
    └── object
        └── object
            ├── object.spin
            └── object

## Implementation

Here is a sample implementation written in Python. It assumes the Spin Standard Library and LameStation SDK are available in the given locations.

```python
#!/usr/bin/env python
import os

def get_next_split(directory, obj):
    pieces = obj.split('.')

    if len(pieces) > 1:
        return os.path.join(directory, pieces[0]), '.'.join(pieces[-len(pieces)+1:])
    elif len(pieces) == 1:
        return os.path.join(directory, pieces[0]), ""
    else:
        return "", ""

def get_path(name, includes):

    for include in includes:
        obj = name
        directory = include

        while len(obj) > 0:
            filename = os.path.join(directory, obj)
            
            if os.path.isfile(filename+".spin"):
                return filename
            elif os.path.isfile(filename):
                return filename

            directory, obj = get_next_split(directory, obj)

    return ""

def file_exists(name, includes):
    filename = get_path(name, includes)
    if filename == "":
        print "NOT FOUND: '"+name+"'"
    else:
        print "    FOUND: '"+filename+"'"

includes = ["/home/brett/Projects/spin-standard-library/library/","/home/brett/Projects/lamestation-sdk/"]

file_exists("", includes)
file_exists("SpatialSoundDemo", includes)
file_exists("SpatialSoundDemo.spin", includes)
file_exists("demos.signal.SpatialSoundDemo", includes)
file_exists("demos.signal.SpatialSoundDemo.spin", includes)
file_exists("demos.signal.SpatialSoundDemo.spin.spin", includes)
file_exists("signal.spatializer.spin", includes)
file_exists("templates.Basic", includes)
file_exists("LameGFX", includes)
```

Running this code should give the following results:

```
NOT FOUND: ''
NOT FOUND: 'SpatialSoundDemo'
NOT FOUND: 'SpatialSoundDemo.spin'
    FOUND: '/home/brett/Projects/spin-standard-library/library/demos/signal/SpatialSoundDemo'
    FOUND: '/home/brett/Projects/spin-standard-library/library/demos/signal/SpatialSoundDemo.spin'
NOT FOUND: 'demos.signal.SpatialSoundDemo.spin.spin'
    FOUND: '/home/brett/Projects/spin-standard-library/library/signal.spatializer.spin'
    FOUND: '/home/brett/Projects/spin-standard-library/library/templates/Basic'
    FOUND: '/home/brett/Projects/lamestation-sdk/LameGFX'
```