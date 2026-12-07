# Sculpt

Utilities for working with Multiresolution sculpt workflows.

## Delete Lower

Makes the currently active subdivision level on a Multiresolution modifier the new base level.

Works across multiple selected objects.

## Rebuild Subdivisions

Lets you choose how many subdivision levels to rebuild and run the process across multiple selected meshes.

## Separate By Loose Parts

Separates geometry by loose parts while preserving Multiresolution sculpt data that would otherwise be destroyed by Blender's default separation workflow.

## Conform Shape

Runs Blender's native **Multiresolution → Shape → Conform Base** operation on all selected mesh objects that have a Multiresolution modifier.

This conforms the base mesh to the multires displacement **without** the extra subdivision heuristic used by **Apply Base**. It corresponds to `bpy.ops.object.multires_base_apply(..., apply_heuristic=False)`.

> **Fixed in H3D Toolkit 1.1.79:** Earlier versions unintentionally called **Apply Base** (the operator's default) instead of **Conform Base**. Update to 1.1.79 or newer for the corrected behavior.

Objects without a Multiresolution modifier are skipped.
