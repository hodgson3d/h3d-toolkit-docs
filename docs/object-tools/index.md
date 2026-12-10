# Object

Object-level utilities for layout, baking preparation, local axes and origins.

## Explode Mesh

A baking-preparation operator that separates overlapping or intersecting geometry so meshes can be baked without nearby geometry interfering with the result.

The tool includes a clustering system that analyses object bounding boxes to keep related objects together.

This is particularly useful for matching high-resolution and low-resolution baking pairs. Objects with nearly identical spatial bounds can remain synchronized while the clusters are exploded away from surrounding geometry.

![Explode Mesh](../assets/images/object/explode-mesh.png)

![Explode Mesh Animation](../assets/gifs/object/explode-mesh.gif)

## Spread Objects

Spreads objects along either a line or a grid.

This is useful for organizing kitbash libraries or laying out large object collections for inspection.

![Spread_OBjects](../assets/gifs/object/spread-objects.gif)

## Rebuild Local Axis

Rebuilds the local axes and origin for selected mesh objects after transforms have been applied.

For each selected mesh object, the tool fits an oriented bounding box to the geometry and uses it to rebuild the local axes.

It can also sample nearest neighbours to encourage consistent axis orientation across many related objects, such as roof tiles.

![Rebuild_Local_Axis](../assets/gifs/object/rebuild-local-axis.gif){ .media-center .media-medium }

## Set Origin

Uses selected mesh components to position and orient the object's origin (multiple objects supported).

The orientation can be aligned to either world space or the selected component normals. When edges are selected, the origin's X axis is aligned exactly to the selected edge direction while the surface normal is derived from the linked faces. For a single selected vertex, the tool builds the orientation from the surrounding one-ring faces and directly connected edges. On quad topology it identifies the true opposite edge pairs around the vertex, follows the local edge-loop direction, and preserves that tangent exactly while fitting the surface normal around it.

Modifier-click behavior:

- **Click** = move and rotate the origin
- **Ctrl + Click** = rotate the origin only
- **Alt + Click** = move the origin only

![Set_Origin](../assets/gifs/object/set-origin-03.gif){ .media-center .media-medium }

## Duplicate Source to Selected

Copies the **active (last-selected) source object** to the world location, rotation and scale of every other selected object. You can use a single mesh or curve, or an Empty with a full child hierarchy.

In **Object Mode**, select the destination objects first, then **Shift-select the source last** so it is active. Run **Duplicate Source to Selected** and choose a duplication method:

- **Linked Duplicates** — separate objects sharing the source's mesh/curve datablocks
- **Independent Copies** — separate objects with copied mesh/curve datablocks
- **Collection Instances** — lightweight instances of a single hidden source template collection

Enable **Include Children** to reproduce the entire source hierarchy, and **Select Results** to select the new copies after placement. The destination objects themselves are left unchanged.

![Duplicate-source-to-selected](../assets/gifs/object/duplicate-source-to-selected.gif){ .media-center .media-medium }

## OBB Match

Automatically matches the position, rotation and scale of one mesh to another using oriented bounding boxes (OBBs) derived from their geometry.

Unlike matching Blender's ordinary local bounding boxes, OBB Match searches for tight-fitting orientations based on the mesh shape. This allows it to align objects even when their rotations have been applied or their local axes differ.

![OBB-match](../assets/gifs/obb-match.gif){ .media-center .media-medium }

## Linked Instance Transform

Changes the **local axes, origin/pivot position and object scale** of meshes duplicated with **Alt + D** without changing their base mesh positions in world space.

Select any linked mesh object in **Object Mode**, then choose **H3D Toolkit → Object → Linked Instance Transform**. The operator automatically finds **every object sharing the same mesh datablock**, even unselected instances or linked copies in other scenes.

Two operation modes are available:

- **Adjust Pivot:** Set **Pivot Position** to Keep Existing, Geometry Bounds, 3D Cursor or Local Offset. Set **Pivot Rotation** independently to Keep Existing, Local Rotation or **3D Cursor** (added in **v1.1.82**). You can therefore match both the cursor's location and its orientation in one operation. **Axis Scale** adjusts the shared pivot scale as before. Blender applies the inverse of the shared pivot change to the mesh data, preserving original geometry positions for all linked copies.

**Using the 3D Cursor:** Position and rotate the cursor, select any linked copy as the active object, and run **Linked Instance Transform → Adjust Pivot**. Set **Pivot Position = 3D Cursor** and/or **Pivot Rotation = 3D Cursor**. The **active copy** takes the cursor's chosen position and/or world-space orientation. Other linked copies receive the equivalent local-basis change, **not** the same cursor world location, so they remain distributed around the scene. The active copy's existing scale is preserved unless Axis Scale is changed.
- **Apply Active Rotation/Scale:** Bake the active object's rotation and/or scale into the shared mesh while updating all linked objects to maintain their current world-space mesh placements.

The tool transforms mesh shape keys as well as base vertices. It creates a single undo step and includes a dialog for its options.

!!! warning "Supported instance types and limitations"

    This operator supports **real mesh objects sharing one mesh datablock** (typically `Alt + D` linked duplicates). It does **not** directly compensate Geometry Nodes instances or Collection Instance empties.

    Parent/child relationships, animation, and constraints can change how objects are evaluated, so the operator refuses these setups rather than risking an incorrect result. Similarly, a combination of non-uniform instance scales and pivot-axis rotations (including cursor alignment) may require shear that Blender object transforms cannot store; the operator rejects such cases. For cursor rotation, the active copy must not have negative/mirrored scale.

    Mesh coordinates are preserved in world space; **origins are intentionally allowed to move**. Some modifiers (particularly those depending on local coordinate systems) may evaluate differently after rebasing. Test on a duplicate or saved version of the scene when using modifier-heavy assets.

    The extension remains installable in **Blender 5.2+**, with newer features primarily developed for Blender 5.3.

