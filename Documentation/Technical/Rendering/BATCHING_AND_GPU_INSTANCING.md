# Batching and GPU Instancing

## Purpose

Control CPU rendering submission overhead and draw calls while retaining shared asset reuse.

## Shared materials first

Buildings and repeated components should use canonical shared Material assets wherever appearance matches. Different material instances or shader variants can prevent batching/instancing or increase state changes.

## GPU Instancing

GPU instancing can draw many instances of the same mesh/material combination efficiently when the shader and render path support it. It is a candidate for repeated windows, props, vegetation or other identical meshes, but not every URP shader/property setup is automatically compatible.

Verify the actual Unity version, shader variant, per-instance data and device support.

## SRP Batcher

The project uses URP. Keep compatible shaders/materials organized so the SRP Batcher can reduce CPU setup work. SRP Batcher and GPU Instancing solve related but different problems; do not assume enabling one means the other is active or optimal.

## Static batching warning

Static batching may reduce draw calls for static geometry, but it can increase memory and may duplicate vertex data for combined objects. Do not mark every repeated building component static and assume this is a free optimization.

## Mesh combining warning

Combining all building parts into one unique mesh per building may reduce Renderer count, but can destroy shared mesh references and create unique geometry data. It can also affect culling granularity. Choose only after measuring.

## Measurement

Use Unity Frame Debugger and Profiler to record:
- Batches and draw calls.
- SetPass calls.
- CPU render thread/main thread time.
- GPU frame time.
- Memory use.
- Whether instancing/batching is actually active.
- Visual and culling correctness.

Prefer a measured combination of shared Mesh assets, compatible materials, SRP Batcher, selective instancing and selective combining. Avoid a one-rule-fits-all policy.
