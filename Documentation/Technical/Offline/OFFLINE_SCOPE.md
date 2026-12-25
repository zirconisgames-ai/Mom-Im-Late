# Offline Runtime Requirements

## Owner decision

The initial release is offline. Do not implement multiplayer, networking, server infrastructure, online accounts or online-only gameplay systems now. A future online mode is outside current scope.

## Required behavior

After the required game content is installed:
- Core gameplay must start and finish without network access.
- Level progression and local game state must work offline.
- Audio, models, materials, textures and other gameplay assets must be available locally.
- Menus, pause, success/failure states and local settings must not depend on a server.
- Do not add a mandatory login or connectivity check for the initial offline version.

## Content downloads

If a future chapter is distributed as an optional/on-demand pack, it becomes available offline only after the pack is downloaded and installed. Clearly distinguish installed chapters from not-yet-downloaded chapters.

## Online future

The possibility of a future online mode is recorded as a later idea only. Do not add networking abstractions, server contracts or multiplayer dependencies now unless a concrete future requirement is approved.

## Technical clarification

Offline does not mean low GPU/CPU/RAM demand. City rendering, physics, animations, audio and storage are still local workloads and must be profiled on Android.
