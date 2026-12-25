# Android Profiling and Size Measurement

## Purpose

Replace speculative size/performance estimates with reproducible measurements from the actual Unity project and Android devices.

## Four independent outputs

For every test build report:

1. Compressed download size for the target device(s).
2. Installed storage after all required content is installed.
3. Runtime CPU RAM and GPU memory, including peak memory during level load.
4. Rendering and simulation performance: average and worst frame time, FPS, CPU/GPU time, draw calls, batches and overdraw where available.

Never use one metric as a substitute for another.

## Baseline required

Before the first representative asset test:
- Build the smallest runnable Android project with current Unity/URP settings.
- Record Unity version, build configuration, scripting backend, stripping/compression settings, target ABI/device configuration and package type.
- Record the device model, Android version, GPU and screen resolution.
- Save the build artifact size and installed size.
- Profile an empty/basic scene.

## Representative content test

Add:
- One detailed apartment.
- One shop building.
- A shared window/balcony/cornice kit.
- Multiple building instances.
- A short road section.
- The intended gameplay camera and lighting.
- A few effects/audio clips.

Confirm shared references first, then compare build size and runtime behavior.

## Profiling tools

Use Unity Profiler for CPU, memory and rendering information. Use Frame Debugger to inspect draw calls, material switches and batching. Use the Build Report/Build Layout tools available in the installed Unity version to identify large assets and dependencies. For GPU-specific memory/performance, use device/vendor tools if needed.

## Test controls

- Test on the same device/resolution/settings when comparing two builds.
- Warm up the scene and repeat runs.
- Measure both typical gameplay and worst-case view with many buildings visible.
- Measure loading spikes and memory after leaving/unloading a level.
- Check thermal throttling during longer sessions.
- Do not compare Editor performance directly with Android player performance.

## Report template

- Build identifier/date.
- Unity version and Android settings.
- Device(s).
- Download size.
- Installed size.
- Peak/steady CPU RAM.
- Peak/steady GPU memory if measurable.
- Average and worst frame time/FPS.
- CPU main-thread and GPU time.
- Draw calls/batches/SetPass calls.
- Largest assets and top category totals.
- Visual quality issues.
- Changes made and measured before/after differences.

## Status

No Android size baseline, device performance baseline or real-device validation has been recorded yet.
