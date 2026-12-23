# Game Vision

## Product identity

- **Title:** Mom, I'm Late!!!
- **Product type:** 3D mobile game for Android as the initial target.
- **Audience:** approximately ages 11–17; the owner has also described the audience more broadly as teenagers.
- **Core fantasy:** a student is late and must navigate a dense urban maze to reach school on time.
- **Camera:** elevated third-person camera, behind and close to the protagonist, angled downward.
- **Core identity:** route navigation, spatial reasoning, time pressure and mandatory item collection.

## What the game is not

- Not an endless runner.
- Not a Subway Surfers-style lane runner.
- Not primarily a random-event game.
- Not a procedurally regenerated maze for the planned Metropoli levels.
- Not initially a traffic simulation or pedestrian crowd simulation.

## Player experience

The player starts outside the apartment building and must immediately choose a route. The city is a structured 3D maze: roads, intersections, roundabouts, branches, dead ends and buildings shape navigation and visibility. Wrong routes can force the player to turn back. The school must not be visible from the spawn point; the correct route should be discovered through navigation.

The player must reach the school gate before the deadline and collect the required items along the way. The game should make route choices readable while still requiring planning.

## Production structure

- **Chapter 1 — LA CITTÀ:** five tutorial levels that teach the core mechanics.
- **Chapter 2 — METROPOLI:** the primary gameplay chapter, planned as 100 fixed deterministic levels. All players encounter the same authored map and item placements for a given level.
- Immediate scope is Chapter 2, Level 1. Do not expand planning into future cities or later chapters unless the owner requests it.

## Visual identity

A colorful, stylized 3D cartoon mobile-game aesthetic. The target should feel polished and readable on a phone, suitable for teenagers, with plausible urban structure and playful presentation. The official selected screenshot from 2026-12-22 is the visual target from installation onward; the actual image asset still needs to be stored in `References/Official_References/` if it is not already present.

## Design pillars

1. **Readable urban maze:** streets and buildings form coherent navigable routes.
2. **Time pressure with agency:** time matters, but the player's route choices determine success.
3. **Purposeful collection:** required objects are part of the route and scoring.
4. **Authored deterministic levels:** level layouts are designed and repeatable.
5. **Reusable production assets:** build a coherent library of prefabs before assembling many levels.
6. **Clear progression:** chapters, levels, records, stars and cosmetic progression.
7. **Mobile readability and performance:** control scene complexity and visual clutter.

## Scope discipline

The first foundation focuses on normal running, movement, camera, collision, one collectible book visual target, and a complete navigable route to the school. Do not introduce sprint, jump, shops, leaderboards, vehicles, moving traffic, procedural generation, interiors or complex random events into the foundation unless the owner explicitly changes scope.
