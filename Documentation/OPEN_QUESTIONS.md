# Open Questions and Unresolved Design

These items are intentionally unresolved. Assistants must not invent answers or turn provisional examples into fixed constraints.

## Gameplay

- What is the fourth mandatory collectible?
- What exact real-time-to-game-time conversion should be used? It must be tested in Unity.
- What are the exact movement speed, acceleration, rotation and mobile control parameters?
- What happens to collected objects and timing on restart/retry?
- What is the exact scoring formula and weighting?
- How are stars calculated on first completion, when there is no personal best?
- What are the detailed failure and completion transitions?

## Level 1 / world

- What are the exact dimensions and proportions of the closed rectangular map? The owner will determine them in Blender.
- What is the owner's final road graph and intended route?
- What are the approved road widths, sidewalk widths and module dimensions? Designers should propose; owner reviews.
- What are the exact positions of spawn, school and each building? Owner decides during manual assembly.
- What is the school footprint, courtyard layout and gatekeeper interaction?
- What continuous collider/barrier arrangement is needed to prevent leaving the boundary?
- Which obstacles are permitted in Level 1 and how do they behave?

## Asset production

- Which six additional building typologies will be approved to reach the initial minimum of 11?
- What are the final dimensions and details of each new building after owner review?
- What is the exact Blender Asset Browser catalog layout and asset-linking strategy after the test asset demonstration?
- What export settings best preserve scale, material assignment, names, collection/group structure and collision metadata into Unity?
- What are the triangle/material/texture budgets after testing representative assets on the target device?
- Which exact road modules are required after the owner's first road-kit review?

## Character and progression

- Final protagonist body/model, rig, animation set and customization implementation.
- Exact upgrade tiers, unlock requirements, balancing values and costs.
- Are speed upgrades available in the first level or only later?
- Detailed cosmetic XP rewards and unlock catalogue.

## Technical

- What exact Unity project structure and input architecture currently exist on disk?
- What Android device/performance baseline should be used?
- What are the save-data requirements?
- Which packages, if any, are required beyond the current Unity/URP baseline?
- What exact map-import and collision-generation workflow will be used?

## References and rights

- The original official visual target screenshot from 2026-12-22 should be added unchanged to the repository.
- The four-building concept PDF and related images should be stored in the repository if the owner wants them included as project references.
- Confirm provenance/license for every third-party model, texture, font, sound and other imported asset.
