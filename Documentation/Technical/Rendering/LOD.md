# Level of Detail (LOD)

## Purpose

Reduce the geometry/shading cost of distant buildings and props while keeping the scene visually stable from the elevated third-person camera.

## Concept

An object can have several mesh representations:
- LOD0: highest intended gameplay detail at close range.
- LOD1: simplified geometry at medium screen size.
- LOD2: broad silhouette and major facade features at far distance.
- Culled: no renderer when the object is too small or otherwise not worth drawing, where safe.

Unity LOD Group transitions are based on screen-relative size, not a universal world-distance value. Tune thresholds using the actual game camera, target aspect ratios and device resolutions.

## Asset guidance

- Prioritize buildings, trees and complex repeated props that occupy enough screen area to justify LODs.
- Preserve silhouette, color blocks and large facade features in lower LODs.
- Remove tiny details before simplifying the main outline.
- Keep collision geometry independent and simple.
- Avoid creating multiple LOD meshes for an object that is almost never visible or already cheap.
- Consider a shared LOD family for repeated canonical components where appropriate.

## Download-size caveat

LOD is not automatically a download-size optimization. Additional LOD meshes add geometry data and can increase build size. Simplification can reduce render cost but should be measured against the bytes added by the extra meshes. LOD textures/materials also need deliberate management.

## Validation

Compare no-LOD and LOD versions from gameplay camera distances. Record:
- LOD triangle/vertex counts.
- Added mesh bytes in the build.
- Transition thresholds and visible popping.
- GPU/CPU frame time.
- Memory use.
- Whether far-away buildings remain readable enough to guide navigation.
