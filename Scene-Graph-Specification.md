+ [Scene Components](#scene-components)
  + [Geometry](#geometry)
    + [Materials](#materials)
    + [Lighting](#lighting)
      + [Punctual Lights](#punctual-lights)
      + [Area Lights](#area-lights)
      + [Other Sources](#other-sources)
  + [Utilities](#utilities)

# Scene Components
A scene is built up from a tree of components.  Components are stacked such that those below/downstream provide some kind of context to the components above/upstream from them.  For example, a stack of material components below a geometry component will render that geometry with the material built up from those components.  And a transform component below all that, will apply that transformation when rendering the object.

## Geometry
There are two kinds of supported base geometries...
+ **Triangle Mesh** - These are the typical triangle meshes we are all familiar with.
+ **Distance Field** - SDFs are special dynamic nodes written by the user in HLSL. They are able to provide values bound to any one or both of the following semantics.
   - `DISTANCE (float)` - Signed distance value used when intersecting surface and traversing empty space efficiently when used with volumentrics.
   - `DENSITY (float)` - Positive density value used when rendering volumetrics.  
  A distance field can also be unbounded, which could be usefull for global volumetric effects.

## Materials
Materials are another type of dynamic node written in HLSL.  A material must provide at least one of the following...
+ **Surface Function** - Characterizes the scattering/absorbtion behavior at the surface material. Valid for **Triangle Meshes** and **SDFs** that provide `DISTANCE`.
+ **Surface SDF** - A distance function that defines a new surface geometry, bounded by our original input geometry. Valid only for **Triangle Meshes** as this involves tracing in tangent space.
+ **Volume Function** - Characterizes the scattering/absorbtion behavior within the volume of the material. Valid for all geometry types.

Materials can be composed together, e.g. Two materials, one which implements a **Surface Function** and another that implements a **Surface SDF** can be composed together to produce the same result as if they were defined in the same material. In this way modular sub-components of materials can be mixed together to produce the desired final material.

## Lighting
### Punctual Lights
Cheap in cost but not physically based as they have zero area.  Good for many cases but can cause problems for specular reflection.
+ **Point** - Emits light uniformly in all directions from a single point.
+ **Directional** - Emits light from a single direction and infinite distance without any falloff.
+ **Spot** - Emits light along a distribution of directions constrained by a cone or frustrum.
+ **Line** - Emits light uniformly in all directions from each point of a line.

### Area Lights
More expensive but closer approximations of real light sources and will yield better specular reflections.
+ **Ball** - Defined by it's `Radius` and emits a uniform hemisphere of light from each surface point.
+ **Disk** - Defined by it's `Radius` and `Angle` which determines the distribution of directions light is emitted from each surface point.
+ **Quad** - Defined by it's `Width`, `Height` and `Angle` which determines the distribution of directions light is emitted from each surface point.
+ **Tube** - Defined by it's `Radius` and `Length` and emits a uniform hemisphere of light from each surface point.

### Other Sources
+ **Light Map** - Bakes static lighting information for all applicable upstream geometry.
+ **SH Light** - Captures low frequency diffuse lighting information of all applicable scene geometry regardless of location in the scene graph, represented as a [Spherical Harmonic](https://en.wikipedia.org/wiki/Spherical_harmonics).
+ **Environment Map** - Bakes prefiltered reflection cubemaps of all applicable scene geometry regardless of location in the scene graph.  Also acts as a **SH Light** built off the cubemaps.
+ **Light Volume** - Builds a sparse octree representation of the applicable upstream geometry, populated with indirect lighting information via [Voxel Cone Tracing](https://research.nvidia.com/sites/default/files/publications/GIVoxels-pg2011-authors.pdf).

Both **Light Maps** and **Light Volumes** that overlap in the geometry they compute lighting for will cooperate, passing light between them in the appropriate locations.  this is good for efficiently lighting a set of rooms and having light bounce between them through an opening. Also good for a large set of objects that are static relative to eachother but not to the rest of the scene or regions of the scene that have lighting updated at different rates.

### Utilities
+ **Transform** - Applies a linear transformation to the context for all upstream components.
+ **Closure** - Groups parallel stacks (spreads) of components into an isolated context that cannot be further added on to.