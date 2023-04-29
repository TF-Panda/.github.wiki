Over the course of development on TF2 Panda, standard techniques have been developed for porting various kinds of assets from Source TF2 into the tfmodels tree.  Below lists the process for porting various kinds of assets.

All TF2 Panda asset types have a source representation and a compiled binary representation.  During the tfmodels build process, the source form assets are compiled into their binary counterparts for fast loading in the game.  Below is a description of the how various asset types are represented.

### Textures
Textures are represented in source form by one or more image files and a corresponding texture description file, `.ptex`.  For example, `hands.rgb` contains the actual image data, and `hands.ptex` will reference `hands.rgb` and define properties for the texture, such as the filtering mode, color space, etc.  When tfmodels is built, `hands.rgb` and `hands.ptex` will be compiled into a single binary `.txo` (Texture Object) file, containing both the image data and texture properties.

Below is an example of a `.ptex` file.
```
{
  image hands.rgb
  format srgb
  wrap clamp
}
```

### Materials
Materials are used to define the appearance of a mesh.  Various material "types" with different kinds of parameters are available.   Each material type has an associated shader that renders the material using the given parameters.  They are analogous to `.vmt` files.

Materials are represented in source form by a `.pmat` file, which is a text file that specifies the material type and values of parameters.  `.pmat` files can also specify fixed-function render state attributes, such as depth test mode, culling mode, etc.  When tfmodels is built, `.pmat` files are compiled into binary `.mto` (Material Object) files.

Below is an example of a `.pmat` file.
```
{
  // Define the material type to use.
  "material"   "SourceMaterial"
  // Parameters for SourceMaterial.
  "parameters" 
  {
    "basetexture"     "door_grate001_metalgrate.ptex"
  }
  
  // Fixed-function render state attributes.
  "cull"   "double_sided"
  "alpha_test"   "greater_equal"
  "alpha_test_ref"   0.37
}
```

### Models
In source form, models are stored as one or more `.blend` files and a single `.pmdl` file.  For an animated character, there will be an additional `.blend` file for each animation.

During the build process, the `.blend` files are exported to `.egg`, which is Panda's intermediate representation of a model, analogous to `.smd`, `.fbx`, etc.  EGG is different from SMD in that it can define all "pieces" of the model in a single file.

The `.pmdl` file is analogous to `.qc`.  It fully defines a model by referencing a `.egg` file and defining properties for the model, such as material groups (skins), animation definitions, LODs, physics properties, and more.

The `.pmdl` file and all referenced `.egg` files are compiled into a single binary `.bam` (Binary Animation and Model) file.

Below is an example of the files used to represent a model during the build process.
```
flowerpot-zero.blend -> exports to flowerpot-zero.egg (base model)
flowerpot-dance.blend -> exports to flowerpot-dance.egg (animation)
flowerpot.pmdl -> references flowerpot-zero.egg and flowerpot-dance.egg, compiles to flowerpot.bam
```
flowerpot-zero.egg:
```
<Group> flowerpot.skeleton {
  <Dart> { 1 }
  <Group> flowerpot_physics {
    <Transform> {
      <Matrix4> {
        1 0 0 0
        0 1 0 0
        0 0 1 0
        0 0 0 1
      }
    }
    <VertexPool> flowerpot_physics {
      <Vertex> 0 {
        -32 15.999997 2.000001
        <UV> {
          0 0
          <Tangent> { 1 0 0 }
          <Binormal> { 0 0.396704 0.461616 }
        }
        <Normal> { -0.793433 0.461616 -0.396704 }
        // body:1
      }
      <Vertex> 1 {
        32 16.000002 2.000001
        <UV> {
          0 0
          <Tangent> { 1 0 0 }
          <Binormal> { 0 -0.240185 0.139761 }
        }
        <Normal> { -0.960613 0.139761 0.240185 }
        // body:1
      }
...
```
flowerpot-dance.egg:
```
<Table> {
  <Bundle> flowerpot.skeleton {
    <Table> "<skeleton>" {
      <Table> body {
        <Xfm$Anim_S$> xform {
          <Scalar> fps { 24 }
          <Char*> order { sprht }
          <S$Anim> h { <V> { -0.003495 } }
          <S$Anim> p { <V> { 89.992988 } }
          <S$Anim> r { <V> { 0.003495 } }
        }
        <Table> armR {
          <Xfm$Anim_S$> xform {
            <Scalar> fps { 24 }
            <Char*> order { sprht }
            <S$Anim> r {
              <V> {
                0 0.144328 3.54661 10.9766 21.7927 35.3457 50.994
                68.0935 86.0002 104.07 121.656 138.114 152.803 165.076
                174.289 -179.407 -175.641 -175.312 -179.091 173 162.187
                155.524 158.002 158.002 158.002 158.002 158.002 158.002
                158.002
              }
            }
            <S$Anim> x { <V> { 28.492493 } }
            <S$Anim> y { <V> { 57 } }
            <S$Anim> z { <V> { 15.783018 } }
          }
        }
...
```
flowerpot.pmdl:
```
{
  model "optchar/flowerpot-zero.egg"

  material_paths [
    "../materials/models/flowerpot"
  ]

  material_groups [
    {
      name red
      materials [ "flowerpot_red.pmat" ]
    }
    {
      name blue
      materials [ "flowerpot_blue.pmat" ]
    }
  ]

  sequences [
    {
      name dance
      anim "optchar/flowerpot-dance.egg"
      fps 24
      loop true
    }
  ]

  physics_model {
    mesh flowerpot_physics
    mass 100.0
  }
}
```

### Asset type conversions
#### VMT -> PMAT
Source Engine `.vmt` files are converted into `.pmat` (Panda Material) files.  `.pmat` is the source form of a material.  When tfmodels is built, they are compiled into binary `.mto` (Material Object) files.

Below is a VMT material, along with the same material converted into PMAT.
![image](https://user-images.githubusercontent.com/32017152/235282669-b079f138-9cff-483b-b7b6-30e469c8da6f.png)

- .vtf -> .tga/.ptex
- .mdl -> .blend/.egg/.pmdl


### Materials
Commonly used materials can be automatically converted from the Source Engine .vmt format to TF2 Panda's .pmat format and registered in tfmodels through use of the `tfmodels/src/port_vmt.py` script.

Material types that can be converted by the script are:
- VertexLitGeneric
- UnlitGeneric
- WorldVertexTransition
- UnlitTwoTexture
- LightmappedTwoTexture

The `port_vmt.py` script will take an input .vmt, 
Other kinds of materials, such as skyboxes, must be converted by hand.  Luckily, .pmat files are very similar to .vmt, and the corresponding material types in TF2 Panda use identical parameter names.

### Static props
The process for porting static props is automated through the use of Python scripts in tfmodels.