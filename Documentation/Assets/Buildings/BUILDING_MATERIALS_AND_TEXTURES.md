# Building Materials and Textures

## Purpose
Keep buildings visually varied and detailed without creating unnecessary duplicate materials and texture files.

## Shared-material strategy
- Create canonical shared Materials for recurring surfaces such as facade plaster, painted trim, roof surfaces, glass, metal railings, wood, stone, pavement and shopfront fabrics.
- Reuse the same Material asset across building prefabs wherever appearance is intended to match.
- Avoid creating a new Material asset for every building when a shared material or supported variation method is sufficient.
- Keep shader choices consistent and compatible with the project's URP version.
- Document intentional exceptions for unique materials.

## Color variation
When two buildings need different facade colors, evaluate:
1. Reuse an existing shared Material if the color is already represented.
2. Use a controlled Material Variant or another deliberate shared-material workflow.
3. Use a supported per-instance color parameter (such as MaterialPropertyBlock where compatible with the renderer/shader path).
4. Use a separate Material asset only when required by the design or rendering constraints.

Changing a shared material asset changes all users of that asset. Do not modify a shared material globally when only one building should change. Use a deliberate variant or per-instance parameter instead.

## Texture reuse
- Reuse common texture maps across buildings.
- Avoid producing near-identical full-resolution texture images for minor visual differences.
- Use consistent texel density where practical.
- Choose texture resolution based on camera distance and visible screen area.
- Use atlases only where the UV/layout and rendering benefit justify them.
- Keep source images editable, but ensure imported runtime textures use appropriate compression settings.

## Texture atlas trade-offs
Atlases can reduce material switches and help organize many small texture regions. They can also waste atlas space, force unrelated assets to share resolution/format, cause mipmap bleeding without padding, make independent updates harder or increase a texture's resolution and GPU memory footprint.

Do not make an atlas solely because it sounds efficient. Compare actual build size, GPU memory, material count and visual quality.

## Required metadata
For each shared Material/Texture record stable name/path, shader/render-pipeline compatibility, texture maps/dimensions, color space/alpha requirements, compression settings, component/building families using it, sharing status and gameplay-camera quality check.

## Status
No final shared building-material catalogue or texture atlas layout is yet verified. Create and test the first shared set with the modular building proof.
