# Building Geometry Budget

## Purpose
Set a measurement method for building geometry without imposing arbitrary limits that make the approved visual style look poor.

## Current evidence
The four building concepts reviewed in December 2026 listed approximately 29,000–44,000 triangles each, with a large fraction attributed to leaves and flowers. These are concept estimates, not measured Unity production meshes.

A proposal to target fewer than 5,000 triangles per building was discussed as an optimization experiment. It is not an approved universal polygon cap.

The owner's estimate of roughly 1.5–2.5 MB for a detailed building is also a hypothesis, not a measured asset size.

## Geometry policy
- Preserve silhouette and recognizable architectural features first.
- Spend geometry on forms visible from the actual elevated gameplay camera.
- Use simple geometry for small details that do not affect silhouette.
- Reuse canonical components rather than model duplicates.
- Consider baked/texture details for very small features when the visual result remains clean.
- Avoid hidden geometry that cannot be seen in gameplay.
- Keep render geometry separate from simple collision geometry.
- Check normal/tangent data and UVs; excessive data can increase storage.
- Consider mesh compression/import settings only after checking visible artifacts.

## Measurement
For each representative building, record Blender polygon/triangle count, Unity imported vertex/index information where available, mesh file size, texture/material dependencies, child object and renderer counts, collider count/complexity, LOD mesh count/total LOD data, build-size contribution and frame-time impact in a representative city scene.

## Test sequence
1. Model one representative building at intended final detail.
2. View it at the real gameplay camera distance.
3. Create a simplified alternative only if it preserves the required appearance.
4. Compare file size, visual difference and runtime performance.
5. Profile on target Android devices.
6. Establish a practical family-specific budget from measured results.

Do not multiply an assumed MB/triangle count across every building to claim a final game size.
