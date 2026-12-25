# Runtime Memory and Level Loading

## Purpose

Keep peak RAM/GPU memory under control while the project grows to many authored levels and large city scenes.

## Storage is not runtime memory

A game can have a large installed asset catalogue but load only the active level and required shared systems into memory. Conversely, an individual high-resolution texture or complex scene may cause a runtime memory spike even when the full download is small.

## Active-level principle

The game uses fixed authored levels. Prefer loading the active level's scene/content and the global systems required for gameplay. On transition, release old level-specific content when safe, then load the next level. Keep only genuinely shared resources resident.

## Shared content

Common assets such as the protagonist base rig, common materials and core shaders can be shared across levels. Ensure the chosen scene/content loading approach does not accidentally duplicate shared dependencies across bundles or additive scenes.

## Asset lifetime

- Identify which assets are global and which belong to one level/chapter.
- Avoid loading every chapter, building model and character skin into RAM at startup.
- Unload level-specific content after transitions when it is no longer referenced.
- Verify that object pools do not retain large unused assets indefinitely.
- Avoid premature complexity: use a simple scene-loading approach first and introduce Addressables only if real requirements justify it.

## Streaming and asynchronous loading

Asynchronous loading can reduce visible stalls but does not eliminate asset memory cost. Manage loading screens/transitions, activation timing and progress feedback carefully. Do not create an elaborate streaming world system for a small finite level unless measurements show it is needed.

## Measurement

Record memory before loading, during peak load, during gameplay and after leaving/unloading a level. Check texture, mesh, animation, audio, object and native allocations separately where tools permit.
