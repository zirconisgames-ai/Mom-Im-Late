# Blender Workflow — Asset Library and Manual Level Assembly

## Purpose

Blender 5.3.1 is the primary creation and map-assembly environment. The owner wants to build Chapter 2, Level 1 manually by selecting reusable assets and placing them visually. The assembled map is then exported/imported into Unity, which remains the Android runtime/game engine.

## Chosen workflow

- Use Blender Asset Browser to browse and place reusable assets.
- Validate the Asset Browser process with one real test asset before producing the full catalogue.
- Proposed working arrangement:
  - A reusable Blender asset-library file for canonical source assets.
  - A separate Blender file for the owner's Chapter 2, Level 1 assembly.
- Prefer linked/reusable assets where practical, so improvements to a canonical asset can propagate without duplicating all source geometry.
- The exact file paths, library linking approach, catalog structure and export method must be tested in Blender 5.3.1 before being marked implemented.

## Owner-controlled Level 1 assembly

The owner, not an AI agent, will manually construct the first level map. AI agents may provide assets, Blender workflow improvements and reviews, but must not choose or assemble the first level layout.

The map is a finite, closed rectangular playable area. Exact dimensions are intentionally undecided until the owner assembles it. Both player spawn and school are inside the boundary. The area outside the boundary remains empty.

The owner will decide:
- Overall rectangle size and proportions.
- Building positions and orientation.
- Road layout, intersections, curves and roundabouts.
- School location and its internal approach.
- Player spawn position.
- Collectible positions and route structure.

## Modular asset requirements

Assets should be easy to place and align:
- Consistent real-world scale.
- Deliberate origin/pivot placement.
- Clear forward direction and rotation conventions.
- Stable object and collection names.
- Reusable materials and manageable geometry.
- Integrated road surface and sidewalks where practical.
- No arbitrary measurement assumptions; designers propose dimensions and the owner reviews them.

## Export to Unity

The assembled Blender map should be transferred as a coherent level environment. Preserve object names and useful grouping so Unity can identify buildings, road modules, school, spawn markers, collectibles and collision boundaries.

Unity remains responsible for:
- Runtime movement and input.
- Physics and collision behavior.
- Camera and gameplay systems.
- UI and screen transitions.
- Level loading, save/progression systems and Android builds.

Buildings visually enclose the maze and block sightlines. Unity must also have reliable collision meshes or invisible boundary barriers so players cannot exit through gaps or exploit map edges.

## Validation checklist

Before declaring the workflow operational:
1. Create one representative asset in Blender.
2. Mark it as an Asset and assign it to an Asset Browser catalog.
3. Open a separate level-assembly .blend file.
4. Locate and place the asset through Asset Browser.
5. Confirm its scale, rotation, origin and linked/reusable behavior.
6. Export it using the selected pipeline.
7. Import it into the actual Unity project.
8. Check scale, orientation, materials, object names and collision approach.
9. Record the actual Blender and Unity versions and the test result.

Do not claim these steps passed unless they were executed in the actual applications.
