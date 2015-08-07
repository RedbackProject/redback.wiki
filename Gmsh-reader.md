As the .msh file does not differentiate lower-dimensional blocks and sidesets, we need to change the Gmsh format (and the Moose's reader).

This will allow us for example to create 2D fractures in a 3D rock matrix.

## Manual change of the .msh file
Find in the file the paragraph that looks like this :

    $PhysicalNames
    4
    2 1 "fracs"
    2 3 "top"
    2 4 "bottom"
    3 2 "volume"
    $EndPhysicalNames`

You want your group `"fracs"` to be a lower-dimensional block instead of a sideset so just write our keyword *lower_dimensional_block* at the end of this line, like this :

    $PhysicalNames
    4
    2 1 "fracs" lower_dimensional_block
    2 3 "top"
    2 4 "bottom"
    3 2 "volume"
    $EndPhysicalNames

The group `"fracs"` will now be recognized as a block like the group `"volume"`.

##Moose's new Gmsh reader

###Coding

To compile only our file and not the entire libmesh, we modified the file [upadte_and_rebuild_libmesh.sh](https://github.com/idaholab/moose/blob/devel/scripts/update_and_rebuild_libmesh.sh).

This file updates and rebuilds libmesh, but we delete the part about `git` to keep our local file. We delete also `rm -rf build` in the compilation section in order to rebuild only the files who changed in the directory ([gmsh_io.C](https://github.com/libMesh/libmesh/blob/master/src/mesh/gmsh_io.C)).
At last, we should know in which loops we need to enter, so we remove the appropriates `if`.

###Installation

* copy [gmsh_io.C](gmsh_io.C) in `~/projects/moose/libmesh/src/mesh/`
* copy [rebuild_libmesh.sh](rebuild_libmesh.sh) in `~/projects/moose/scripts`
* export `MOOSE_JOBS=4`
* from there (`~/projects/moose/scripts`) run `./rebuild_libmesh.sh`

###Usage

When the mesh is loaded on peacock, it will recognize the groups tagged with *lower_dimensional_block* as blocks.