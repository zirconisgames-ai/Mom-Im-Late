# Modular Road Asset System

## Purpose
Create a reusable road kit for manually assembling fixed city levels in Blender. Road components should be reusable across many levels without duplicating their core geometry and materials.

## Current owner direction
- Roads are produced after the initial building set.
- Road surface and sidewalks should be integrated in the modules where practical.
- Curved streets, roundabouts, intersections, branches and dead ends are important to the urban-maze layout.
- Designers may propose module sizes and variants; the owner reviews dimensions. No unapproved provisional dimensions are fixed.
- The owner manually assembles Chapter 2, Level 1. AI agents must not decide its final street layout.

## Candidate module families
- Straight segments in multiple lengths.
- Gentle and tight curved segments.
- T-junctions.
- Four-way intersections.
- Roundabouts and approach segments.
- Dead ends/cul-de-sacs.
- Sidewalk/curb transition pieces.
- Crosswalk and road-marking variants where approved.
- Driveway, entrance-road and courtyard transition pieces.
- Optional collision/boundary helper pieces for Unity.

## Reuse architecture
- Share road surface, curb, sidewalk, marking and trim materials.
- Reuse canonical straight/curve/intersection meshes where dimensions and shape permit.
- Use transforms or supported modular connection rules rather than exporting duplicate geometry for every placement.
- Create a new mesh variant only when geometry genuinely differs.
- Use modular connection points/pivots consistently so pieces snap together without gaps or overlaps.

## Blender-to-Unity requirements
- Establish metric scale, forward axis and pivot conventions.
- Preserve stable names and module grouping.
- Avoid relying on complex render meshes as the only collision solution.
- Test intersections, curved joins, curbs and sidewalk continuity in Unity.
- The Unity road prefab should provide a simple and reliable collision setup if required by gameplay.

## Performance
- Reuse shared road materials and meshes.
- Avoid a separate unique material for each road segment unless required.
- Profile renderer count and draw calls; avoid both one-GameObject-per-tiny-detail excess and giant unique meshes that destroy modular reuse.
- Use LOD only if the road geometry is complex enough and visible far enough to justify it.

## Asset record
Record module ID, dimensions, pivot/connection points, mesh/material references, triangle count, collider setup, intended connections, file size, measured build contribution and tested status.

## Status
Road-system direction is approved at a high level. Exact catalogue, dimensions and Unity prefabs remain to be designed, reviewed and tested.

## Free module combination and connection compatibility

Road modules are independent of building typology. A road segment, curve, junction, roundabout, dead end or transition is not reserved for a particular building category or storefront. There are no prescribed sequences such as one road type only following another specific type.

The owner may combine road modules in any layout that serves the authored maze. Connection geometry still has to meet physically: road widths, curb/sidewalk edges, elevations, lane surfaces and connector/pivot positions must line up. This is a geometric fit requirement, not a semantic pairing or zoning rule.

Do not encode forced building-to-road pairings or fixed road-type sequences in the asset library.