# Technical Documentation Index

This directory separates technical requirements by one responsibility per document. It describes the intended architecture; it does not claim that systems are already implemented.

## Android build size and asset compression
- [Android Size Budget](Android/ANDROID_SIZE_BUDGET.md) — complete-game download target and accounting rules.
- [Texture Compression](Android/TEXTURE_COMPRESSION.md) — Android texture formats, resolution and quality checks.
- [Mesh Compression](Android/MESH_COMPRESSION.md) — geometry storage, import compression and limitations.
- [Audio Compression](Android/AUDIO_COMPRESSION.md) — audio import settings, formats and quality checks.
- [Android Profiling and Size Measurement](Android/ANDROID_PROFILING.md) — reproducible measurement of download, installed size, RAM and FPS.

## Rendering performance
- [Rendering index](Rendering/README.md)
- [Level of Detail (LOD)](Rendering/LOD.md)
- [Frustum Culling](Rendering/FRUSTUM_CULLING.md)
- [Occlusion Culling](Rendering/OCCLUSION_CULLING.md)
- [Batching and GPU Instancing](Rendering/BATCHING_AND_GPU_INSTANCING.md)

## Runtime memory
- [Runtime Memory and Level Loading](Memory/RUNTIME_MEMORY_AND_LEVEL_LOADING.md) — active-level content, peak memory and unloading.

## Distribution
- [Google Play Delivery](Delivery/GOOGLE_PLAY_DELIVERY.md) — AAB, device-specific download and optional asset packs.

## Offline scope
- [Offline Runtime Requirements](Offline/OFFLINE_SCOPE.md) — what must work without network access.

## Global rules
- Do not use LOD or culling as a claim that the APK/AAB download becomes smaller; they primarily reduce rendering work.
- Do not confuse download size, installed storage, RAM/GPU memory and frame rate.
- Measure on a real Android build and representative devices before deciding final budgets.
- Do not introduce Addressables or Play Asset Delivery prematurely; assess actual measured needs first.
- See [Technical Architecture Index](../TECHNICAL_ARCHITECTURE.md) for the high-level system map.
