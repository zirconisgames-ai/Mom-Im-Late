# Frustum Culling

## Purpose

Avoid rendering objects that are outside the camera's view.

## How it works

The camera has a viewing volume (frustum). Unity can exclude renderers whose bounds are outside that volume from normal rendering. This is a standard baseline behavior for ordinary renderers.

## Project implications

The urban maze contains many buildings, but elevated third-person framing means some objects behind the camera or outside the screen do not need to be drawn. Keep renderer bounds accurate; incorrect bounds can cause popping or missing objects.

## Limits

Frustum culling does not remove assets from the application package and does not guarantee that off-screen objects consume no CPU/RAM. GameObjects, colliders, scripts and loaded meshes may still exist.

## Validation

Use Frame Debugger/Profiler and a representative scene to confirm that objects outside the camera frustum are not submitted for rendering. Check unusually large buildings and combined meshes whose bounds may cover much of the screen.
