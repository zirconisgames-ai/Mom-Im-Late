# Environment Prop Reuse

## Purpose
Create secondary environment detail that makes the city feel complete while reusing a small set of canonical, lightweight assets.

## Priority
Environment props are a later priority than the first building set and modular road kit. Do not delay the first playable map foundation to model a large decorative catalogue.

## Candidate prop families
- Trees and shrubs.
- Planters and flower boxes.
- Street lamps.
- Fire hydrants.
- Benches.
- Bins and recycling containers.
- Signs and street-name plates.
- Fountains.
- Bollards and barriers.
- Low ornamental pedestrian railings; the owner approved the black low railing shown in Urban Streetscape Reference 01 as a reusable design concept (`MIL_Railing_Pedestrian_Low_01`).
- Roadworks/parade/event blockers if approved for specific levels.

## Reuse rules
- Create canonical models for repeated props.
- Reuse mesh/material/texture references for identical props.
- Use a small number of silhouette variants where visual variety matters.
- Use material/color variation carefully; avoid duplicating high-resolution textures for minor differences.
- Use simplified collision only where the prop needs to block or interact with the player.
- Keep decorative props non-colliding when collision is not needed.
- Ensure repeated vegetation and small props do not create an excessive Renderer/draw-call count.

## Level visibility
Use the actual elevated gameplay camera to decide which details deserve geometry. Small details that cannot be read at gameplay distance may use simpler meshes or be omitted. This is not permission to make prominent props pixelated or visually poor.

## Measurement
Record mesh and texture sizes, triangle count, renderer/material count, collider needs, LOD if justified and Android build contribution.

## Status
The low black ornamental pedestrian railing is approved as a visual/asset concept, but no production model or dimensions have been approved yet. Other families remain candidates. Building and road foundations take priority.
