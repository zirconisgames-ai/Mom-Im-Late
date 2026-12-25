# Android Player Configuration

## Purpose
Define the Android-specific Unity settings that must be inspected and tested. This is a checklist, not a set of settings claimed to be already configured.

## Scope
Initial release: Android, offline gameplay. No multiplayer/networking or online-only requirement.

## Settings to inspect
- Build system and Android App Bundle (AAB) output.
- Minimum and target Android API levels.
- Supported CPU architectures/ABIs.
- Scripting backend and managed code stripping.
- Graphics APIs and URP renderer configuration.
- Color space and quality settings.
- Texture compression and platform overrides.
- Multithreading/job configuration where appropriate.
- IL2CPP code generation/build options.
- Application identifier, versioning and signing configuration.
- Internet permission: avoid requesting permissions not required by the offline release.
- Asset delivery configuration only if later approved.

Do not choose values without checking the actual Unity version, device support requirements and Google Play policy at release time.

## Performance profile
Test on representative low/mid-range Android devices, not only a development PC or Unity Editor. Record screen resolution, GPU, OS version, thermal behavior, CPU/GPU frame time, peak RAM and loading time.

## Size profile
Record AAB upload size, device-specific Play download estimate, installed storage and cumulative complete-game download after all required content/asset packs are installed.

## Acceptance targets
- Complete planned game download ideally below 1.0 GB.
- 1.1–1.2 GB may be tolerated if the content justifies it.
- Above approximately 1.2 GB triggers an optimization/re-scope review.
- Earlier 2 GB figure is an outer provisional ceiling, not the target.
- Exact FPS/frame-time target and minimum device matrix remain open decisions.

## Status
No Android Player settings were changed or verified in the Unity Editor during this documentation task.
