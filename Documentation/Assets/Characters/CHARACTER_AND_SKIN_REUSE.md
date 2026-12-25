# Character and Skin Asset Reuse

## Current game direction
The protagonist is a 16-year-old boy, approximately 1.70 m tall, with the current base visual concept of a red hoodie and blue backpack. The final production model, rig and animation set are later work. The initial release is offline.

The owner wants character customization and future character variants to be considered in the asset budget. Some skin concepts may have their own appearance, voice and movement. Exact character/skin count is not approved.

## Shared foundation
Where compatible, reuse the character controller and gameplay scripts, skeleton/rig and bone naming, animation clips and Animator Controller/state logic, base body mesh, common facial/eye/hand components, shared materials and texture sets.

Do not duplicate the whole character controller, rig or compatible animation library for a clothing skin.

## Skin categories
1. **Material/color skin:** changes material parameters or texture appearance while using the same geometry.
2. **Clothing variation:** swaps a shirt, hoodie, trousers, shoes or backpack mesh while retaining compatible rig and animations.
3. **Body-shape variation:** uses a genuinely different body mesh or proportions; this adds unique geometry and may need rig adjustments.
4. **Animation variation:** introduces unique animation clips or altered motion. Store only the genuinely new clips.
5. **Voice variation:** adds voice recordings. Audio size depends on line count, duration, channels and codec.

A skin that changes only the hoodie color should be much cheaper than a completely different character with new geometry, animations and voice.

## Performance and memory
- Reuse animation clips where compatible.
- Avoid loading every unlocked/locked character mesh into runtime memory if only one is selected/active.
- Load only the chosen character and necessary customization assets when practical.
- Profile skin switching, materials and mesh changes on Android.
- Verify that per-instance material variation does not break intended batching or create excessive material instances.

## Measurement
For each skin, record incremental download/build size and memory separately: new mesh data, textures, materials/shaders, unique animation clips, voice/sound files, runtime memory while selected and whether the skin shares rig/controller/animations with the base character.

Do not assign arbitrary MB-per-skin estimates before a representative base character and first variants are measured.
