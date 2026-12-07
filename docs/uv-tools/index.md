# UV

Utilities for UV cleanup, debugging, error detection and fast unwrapping.

## Select Objects From UV Selection

A UV debugging utility that lets you quickly isolate and inspect problematic geometry from a UV selection.

Because visualizing UVs often requires the whole model to be in Edit Mode, this tool helps identify the objects associated with the selected UVs.

![Select_Objects_From_UV_Selection](../assets/gifs/uv/selection-objects-from-uv-selection.gif){ .media-center .media-medium }

## Select UV Errors

A combined UV error checker that can detect:

- zero-length edges
- degenerate UVs
- overlapping UVs
- stretching
- UDIM crossing
- proximity to UDIM borders

## Box Unwrap

Automatically cuts seams and unwraps cube-like topology.

The tool can bias seams away from the camera-facing side and aims to keep the result as a single UV island. It also detects whether the topology is manifold or non-manifold and adjusts seam cutting accordingly.

![Box Unwrap](../assets/gifs/uv/box-unwrap.gif){ .media-center .media-medium }

## Cylinder Unwrap

Cuts seams and unfolds cylinder-like topology.

The main quad body is straightened into a clean rectangular UV grid while the caps are left untouched. It can also hide the seam based on the current camera/view angle when the tool is run.

![Cylinder Unwrap](../assets/gifs/uv/cylinder-unwrap.gif){ .media-center .media-medium }

## UV Unfold Axis

Conformally unfolds selected UVs along one axis while keeping the other UV coordinate fixed. Unlike strip-only straightening tools, it uses a triangle-based solver that works on quads, triangles and n-gons without modifying the mesh topology.

In **Mesh Edit Mode**, select the UVs you want to adjust, then choose **H3D Toolkit → UV → UV Tools → UV Unfold Axis**. The operator is directly below **Box Unwrap** and **Cylinder Unwrap**.

In the operator's **Adjust Last Operation** panel, set:

- **Unfold Axis:** X (U) moves horizontal UV coordinates while keeping V fixed; Y (V) moves vertical UV coordinates while keeping U fixed.
- **Strength:** Blends between the original layout and unfolded result (0–1).
- **Shape Preservation:** Optional soft anchoring to the original UV locations (0–1).
- **Solver Iterations:** Maximum iterations used by the conformal solver.
- **Preserve Pinned UVs:** Keeps pinned UVs in place.
- **Prevent Flips:** Reduces the adjustment if it would invert previously valid UV triangles.

  ![Unfold_Axis](../assets/gifs/uv/unfold-axis.gif){ .media-center .media-medium }

Supports multiple meshes in Edit Mode, preserves UV seams/island boundaries, and leaves the non-selected or pinned UVs fixed. Extremely constrained layouts may limit the amount of unfolding when flip prevention is enabled.

## Grid Layout

Preserves repeating-object UVs and arranges them into a clean layout.

It creates vertical columns of stacked UVs, then moves horizontally to begin another column when capacity is reached. If the objects exceed one UDIM tile, layout continues into the next UDIM.

Works with both object and group selections.

**Object layout**

![Grid Layout Object](../assets/gifs/uv/grid-layout-object.gif){ .media-center .media-medium }

**Group layout**

![Grid Layout Group](../assets/gifs/uv/grid-layout-group.gif){ .media-center .media-medium }

[View Grid Layout on Superhive](https://superhivemarket.com/products/stack-unstack-uvs-udims-supported)

## UV Set Tools

Multi-object UV set utilities for:

- renaming UV sets
- deleting UV sets
- setting the active UV set
- creating UV sets
- adding UV sets 
- selecting UV sets by name
- deleting UV sets by name 
- transferring UV coordinates from one named UV set to another

![UV_Sets](../assets/images/uv/uv-sets.png){ .media-center .media-medium }

## Transfer UV Set

Under **UV → UV Sets**, enter the **Source** UV Set and **Target** UV Set names, then click **Transfer**. This copies the complete per-face-corner UV layout from the source to the target on every selected mesh, preserving island shapes and boundaries. The mesh's edge seam flags are not changed.

An existing target UV set is overwritten. If the target does not exist, it is created automatically (provided the mesh has room for another UV set). Meshes without the named source are skipped. Linked objects sharing the same mesh data are processed only once.

Works in Object Mode and Mesh Edit Mode.

## Delete Non-Active UV Sets

Removes all UV sets except the currently active UV set.

This is useful after a large UV layout when geometry has accidentally been unwrapped across multiple UV sets and you want to collapse the scene back down to a single active set.
