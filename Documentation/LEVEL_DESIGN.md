# Level Design Standard

## Chapter 2 — Metropoli

The current target is Level 1. Metropoli levels are planned as fixed, authored, deterministic layouts: every player sees the same map and object placement for the same level.

## Level brief template

Each level should specify:
- Level ID and title.
- Chapter and intended learning/challenge.
- Spawn location and orientation.
- Goal location and valid school entrance.
- Road graph: nodes, segments, junctions, roundabouts and dead ends.
- Building/prop layout and visibility blockers.
- Required collectible IDs and exact placements.
- Time budget and difficulty assumptions.
- Intended route and alternative/wrong routes.
- Collision and navigation constraints.
- Camera occlusion checks and sightline requirements.
- Completion/failure conditions.
- Performance budget and target device.
- Test checklist and status.

## Level 1 design constraints

- Start outside an ordinary residential apartment.
- Immediate left/right route decision.
- School not visible from spawn.
- Narrow, coherent streets and sidewalks.
- Multiple route choices, branches and potential dead ends.
- Curved roads and roundabouts where appropriate.
- One correct approach to the school.
- School courtyard/entrance and gatekeeper.
- Initial world has no traffic or pedestrian crowds.
- Required collectibles must be integrated into route design.
- The current visual reference composition contains a single book collectible in front of the protagonist.

Do not invent a finished map layout or claim Level 1 is playable until it has been built and tested.
