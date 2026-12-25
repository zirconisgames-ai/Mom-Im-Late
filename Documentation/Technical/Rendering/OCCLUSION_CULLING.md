# Occlusion Culling

## Purpose

Evaluate whether buildings and other opaque structures can hide street/building sections from the camera, reducing unnecessary rendering in the dense city.

## Why this may help MIL

Buildings are deliberately close together and function as sightline blockers in the maze. This can create useful occlusion: the player should not see the entire city at once.

## What it does not do

Occlusion culling is not a storage/download optimization. It does not unload hidden assets from RAM or remove their colliders/scripts. Unity's baked visibility data and runtime processing also have memory and CPU costs.

## Evaluation rules

- Start with a representative section of the actual urban layout.
- Use appropriate static/occluder/occludee settings according to Unity's installed version and documentation.
- Ensure large open streets and curved intersections do not produce incorrect visibility.
- Keep visibility conservative: never hide an object that should be visible.
- Measure baked data size, runtime memory, CPU time and rendering savings.
- Compare a build with occlusion culling against the same content without it.

## Decision gate

Keep occlusion culling only if the Android profiling shows a meaningful net benefit. If baked data, CPU or memory cost outweighs saved GPU work, use simpler visibility management instead.
