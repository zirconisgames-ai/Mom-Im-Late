# Android Complete-Game Size Budget

## Owner target

The current preferred target is for the **complete planned game**—all chapters, buildings, characters/skins, audio and other required content together—to require ideally less than 1.0 GB of download.

| Range | Current owner interpretation |
|---|---|
| Below 1.0 GB | Preferred target |
| 1.0–1.1 GB | Slightly above preference; review composition |
| 1.1–1.2 GB | May be tolerated if the delivered content justifies it |
| Above approximately 1.2 GB | Trigger serious optimization/re-scope review |
| 2 GB | Earlier provisional outer ceiling, not the target |

These are product preferences stated on 2026-12-25, not technical guarantees or measured build sizes. The owner may revise them.

## Scope of the budget

Count all unique content that the player needs to download to obtain the complete planned game. Do not treat later chapter downloads as free or outside the full-game budget.

If chapters are delivered in separate packs, report:
- Initial app download.
- Initial installed footprint.
- Each chapter/asset-pack download.
- Cumulative download after all chapters are acquired.
- Final installed footprint after all content is installed.

## Four measurements that must never be confused

1. **Download size:** compressed bytes transferred from Google Play for a specific device configuration, including required asset packs.
2. **Installed storage:** space occupied on the device after install and extraction.
3. **Runtime memory:** RAM and GPU memory while the app runs, including peak memory during scene/level loading.
4. **Rendering performance:** CPU/GPU frame time, draw calls, overdraw and achieved frame rate.

LOD and culling mainly influence rendering. Texture, mesh and audio compression can influence stored/downloaded content. Loading only one level at a time can reduce runtime memory but does not reduce the total content required for the complete game.

## Budget ledger

Maintain measured totals for:
- Base application and Unity runtime.
- Common shaders and shared materials.
- Shared building component library.
- Unique building geometry/details.
- Roads, junctions and sidewalks.
- Environment props and vegetation.
- Protagonist, rig, animations, skins and character voices.
- Music, ambience and sound effects.
- Level data/scenes and special chapter content.
- Asset packs and delivery metadata.

For every category, record source asset size, imported Unity size, actual Android build contribution and whether the content is shared or unique.

## Current assumptions that are not measurements

- The owner's 1.5–2.5 MB per detailed building figures are hypotheses.
- A hypothetical 1 MB window reused through a shared Mesh reference does not create 200 copies of the 1 MB mesh.
- Real build contribution depends on Unity serialization, compression, texture dependencies, stripping, platform settings and the delivery configuration.
- No representative Android build or Play Console download-size report has yet established a baseline.

## Decision gate

Before producing the full asset catalogue, build a small but representative Android test slice and measure it. If projected full-game download is trending above 1.2 GB, present the owner with a category breakdown and concrete optimization choices. Do not silently downgrade the visual target or move content to optional downloads to disguise the cumulative total.
