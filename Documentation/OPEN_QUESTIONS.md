# Open Questions and Unresolved Design

These items are intentionally unresolved. Assistants must not invent answers.

## Gameplay
- What is the fourth mandatory collectible?
- What exact real-time-to-game-time conversion should be used? It must be tested in Unity.
- What are the exact movement speed, acceleration, rotation and mobile control parameters?
- What happens to collected objects and timing on restart/retry?
- What is the exact scoring formula and weighting?
- How are stars calculated on first completion, when there is no personal best?
- What are the detailed failure and completion transitions?

## Level 1 / world
- What are the exact dimensions and coordinates of the Chapter 2 Level 1 map?
- What is the final road graph and intended route?
- What are the exact road widths, sidewalk widths, building heights and camera parameters?
- What are the complete dimensions and facade details of the apartment prefab beyond the recorded constraints?
- What is the exact school footprint, courtyard layout and gatekeeper interaction?
- Which obstacles are permitted in Level 1 and how do they behave?

## Character and progression
- What are the exact upgrade tiers, unlock requirements, balancing values and costs?
- Are speed upgrades available in the first level or only later?
- What are the detailed cosmetic XP rewards and unlock catalogue?

## Technical
- What exact Unity project structure and input architecture currently exist on disk?
- What Android device/performance baseline should be used?
- What are the save-data requirements?
- Which packages, if any, are required beyond the current Unity/URP baseline?

## References and rights
- The original official visual target screenshot from 2026-12-22 must be added to the repository.
- Confirm provenance/license for every third-party model, texture, font, sound and other imported asset.
