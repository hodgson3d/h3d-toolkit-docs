# Curve

Curve-based modelling, conversion and deformation utilities.

## Resample Curve/Edge

Adds a Geometry Nodes modifier that allows an edge or curve to be resampled through modifier controls.

The bundled Geometry Nodes group was refreshed in H3D Toolkit **1.1.77**. Running the operator on an existing Blender project also upgrades modifiers using the previous `Resample Curve/Edge` group; matching modifier input settings are carried over where possible.

![Curve Deform Verts](../assets/gifs/curve/resample-edges-curves.gif)

## Edge/Curve Pipe

Adds a Geometry Nodes modifier that turns an edge or curve into a tube or pipe.

![Edge/Curve Pipe](../assets/images/curve/edge-curve-pipe.png)

The generated pipe includes automatic UVs and can use a custom profile.

The bundled `EdgePipe` Geometry Nodes group was updated again in H3D Toolkit **1.1.78** using the `CurveToMesh_1_3.blend` asset (Blender **5.3+**). Running the operator in an existing Blender project upgrades modifiers using the previous group, preserving matching modifier input settings where possible. Old node groups remain in the project if other data still references them.

## Separate By Loose Parts

Separates curves by loose parts, similar to Blender's mesh **Separate by Loose Parts** workflow.

## Align Curve Direction

Attempts to make curves with a similar flow use the same curve direction. (Works in both edit and object mode)

![Curve Deform Verts](../assets/gifs/curve/align-curve-direction.gif)

## Smooth Tilt (Gentle)

A more sensitive alternative to Blender's built-in Smooth Tilt operator, designed to provide finer control over softening out the twists in curves.


![Smooth_Tilt_Gentle](../assets/gifs/curve/smooth-tilt-gentle.gif)

## Tube 2 Curve

Converts tube or pipe geometry back into a center curve. Works on even very complex geometry such as trees and branches.

![Tube_2_Curve](../assets/gifs/curve/tube-2-curveB.gif)
