# Adding 3D Objects Guide

The Goal is to use .glb files as they are optimized for use in browser/WebGL and in comparrison to gltf they are even smaller.
The loading Time as we experienced gets more than cut in half by using glb instead of .obj files. (smaller size + no translation inside the browser)

## If using .obj Files

.obj files can be created and exported with almost every 3D Program. Therefore we use them in our pipeline.
We use Womp and Blender to create our 3D models.

The exported .obj files can be placed anywhere inside the /public folder.
We prefer to place each model in its own folder.
Each model has several files associated with it:
.obj - this file holds the geometry definitions
.mtl - this file has references and definitions material, color, normal map, etc
.png - mutliple pngs store the actual texture data

### Renaming

We rename the .obj and .mtl file so that they can be better organised.
Renaming the .mtl file means we need to update the reference inside the .obj file.

Renaming `00000.mtl` and `00000.obj` -> `object_name.mtl` and `object_name.obj`

object_name.mtl

```
mtllib object_name.mtl
o 00000
usemtl 00000
```

and the .mtl file can stay the same when the pngs aren't renamed

### Converting

Use the `convert_script.sh` to convert all .obj files inside a given folder to .glb or .gltf
For all files run `convert_script.sh public`
For only a specific file or folder `convert_script.sh public/Folder/object.obj`


The convert_script uses the obj2gltf and gltf-pipeline tools to convert and draco-compress the object files which than can be loaded with the DracoLoader.
