# Rendering Performance Documentation

This area covers the work needed to keep the detailed city visually rich and responsive on Android.

## Topics
- [LOD](LOD.md) — lower-detail meshes at smaller screen-space sizes.
- [Frustum Culling](FRUSTUM_CULLING.md) — skip renderers outside the camera view.
- [Occlusion Culling](OCCLUSION_CULLING.md) — skip hidden renderers where the CPU/baked-data trade-off is worthwhile.
- [Batching and GPU Instancing](BATCHING_AND_GPU_INSTANCING.md) — reduce rendering submission overhead for compatible assets.

## Rules

- The real gameplay camera and Android device are the basis for decisions.
- No single technique is automatically optimal for every asset or scene.
- LOD and culling are primarily rendering optimizations; they do not automatically reduce download size.
- Keep shared asset references intact when using rendering optimizations.
- Profile CPU time, GPU time, draw calls, batches, overdraw and memory before/after each change.
- Do not enable every option globally without a representative A/B test.
