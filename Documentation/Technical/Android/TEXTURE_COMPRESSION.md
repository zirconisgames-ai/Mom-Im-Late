# Android Texture Compression

## Purpose

Control downloaded texture data and runtime GPU memory while preserving a clean, detailed image from the actual gameplay camera.

## Rules

- Choose texture resolution based on the object's screen-space size, viewing distance and importance.
- Do not use large textures on tiny props or distant surfaces without visual justification.
- Reuse shared texture maps where buildings/components genuinely share surface appearance.
- Use texture atlases only when UV layout, material count and memory trade-offs make sense.
- Record alpha-channel requirements; alpha can affect storage and supported compression choices.
- Prefer platform-appropriate GPU texture compression rather than assuming one format is ideal for every Android device.
- The minimum Android device/GPU support matrix must be decided before finalizing format choices.

## Format selection

ASTC and ETC2 are candidates depending on device support, visual quality and compression ratio. Do not blindly force ASTC or ETC2 without checking the target GPU coverage and Unity's actual Android build behavior. If multiple device groups need different texture formats, use Unity's platform override strategy where appropriate and measure the resulting Play delivery variants.

## Runtime memory versus download size

Compressed texture formats can reduce both stored asset data and GPU memory, but actual outcomes depend on format and device. Mipmaps increase stored texture levels but can improve sampling and reduce aliasing. Mipmap streaming can control which mip levels are resident for the current view; it does not remove all texture content from the downloadable build.

## Visual validation

Check:
- Gameplay camera at target resolution.
- Close-up facade details.
- Color gradients and smooth surfaces.
- Transparent leaves, signs and windows.
- Mipmap transitions and distant aliasing.
- Compression artifacts around edges and text.
- Texture quality on the lowest supported Android device.

## Measurement record

For each texture set, record source dimensions, imported dimensions, source size, Unity compressed size, selected format, mipmap setting, alpha use, GPU memory estimate where available, Android build contribution and visual check result.

## Do not

- Treat "smaller texture" as the only solution to an oversized build.
- use aggressive compression without visual inspection.
- duplicate a full texture set for a trivial color change.
- confuse mipmap streaming with download-size reduction.
