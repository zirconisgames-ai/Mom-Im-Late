# Technical Architecture — Index

This document is the high-level map of technical specifications. Keep detailed rules in focused documents under the relevant subfolder.

## Platform and ownership
- Target platform: Android.
- Runtime/game engine: Unity 6.
- Reported editor baseline: 6000.6.5f1.
- Reported render pipeline: URP 17.2.1.
- 3D authoring and manual map assembly: Blender 5.3.1.
- The initial game is offline. No multiplayer/networking systems now.
- See [Unity Project Baseline](Unity/UNITY_PROJECT_BASELINE.md), [Unity Documentation Index](Unity/README.md) and [Offline Scope](Technical/Offline/OFFLINE_SCOPE.md).

## Size and delivery
- Complete-game download target ideally below 1.0 GB.
- 1.1–1.2 GB may be tolerated if the content justifies it.
- Above approximately 1.2 GB triggers an optimization/re-scope review.
- 2 GB remains a provisional outer ceiling, not the target.
- See [Android Size Budget](Technical/Android/ANDROID_SIZE_BUDGET.md) and [Google Play Delivery](Technical/Delivery/GOOGLE_PLAY_DELIVERY.md).

## Specialist technical topics
- [Technical Documentation Index](Technical/README.md)
- [Rendering Performance](Technical/Rendering/README.md)
- [Runtime Memory and Level Loading](Technical/Memory/RUNTIME_MEMORY_AND_LEVEL_LOADING.md)
- [Android Profiling and Size Measurement](Technical/Android/ANDROID_PROFILING.md)
- [Blender-to-Unity Import Pipeline](Unity/BLENDER_TO_UNITY_IMPORT_PIPELINE.md)
- [Android Player Configuration](Unity/ANDROID_PLAYER_CONFIGURATION.md)

## Four metrics — never combine them
1. Compressed download size.
2. Installed storage.
3. Runtime CPU RAM and GPU memory.
4. CPU/GPU frame time and achieved FPS.

LOD and culling mainly reduce rendering work; they do not automatically reduce download size. Shared assets and compression can reduce stored content. Loading only the active level can reduce runtime memory. Measure each separately.

## Validation
No Unity Editor settings, models, prefabs, scenes, Android builds or device performance results are considered implemented/tested unless the real project and corresponding test were actually inspected and run.
