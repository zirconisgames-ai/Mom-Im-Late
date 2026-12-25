# Android Mesh Compression and Geometry Storage

## Purpose

Reduce mesh storage where practical without damaging silhouettes, shading or the required building detail.

## Geometry data

Mesh storage can include vertex positions, normals, tangents, UV coordinates, colors, skin weights, indices and additional imported attributes. Unnecessary attributes and duplicated meshes can increase the data stored in the project/build.

## Rules

- Reuse the same canonical Mesh asset for repeated components.
- Avoid importing visually identical geometry as separate independent meshes.
- Remove unused geometry and attributes when they are not required.
- Keep UVs and normals correct; do not strip data that is required for rendering.
- Use simpler collision meshes; collision geometry does not need to reproduce every facade detail.
- Evaluate Unity mesh compression/import settings using representative assets.
- Check visual artifacts, especially on thin railings, rounded edges and small repeated details.
- Record both source geometry and Unity imported mesh statistics.

## Important distinction

Mesh compression may reduce the stored size of mesh data. It does not necessarily reduce runtime memory by the same proportion because Unity may decompress or upload data into GPU-specific representations. Compression also does not replace mesh reuse.

## Test method

Use one detailed building and several repeated modular components. Compare:
- Uncompressed and compressed build contribution.
- Imported mesh statistics.
- Visible shape/shading changes.
- Runtime RAM/GPU memory.
- CPU/GPU frame time.

Do not set a universal triangle or MB target from one test model. Establish budgets by asset family and gameplay camera distance.
