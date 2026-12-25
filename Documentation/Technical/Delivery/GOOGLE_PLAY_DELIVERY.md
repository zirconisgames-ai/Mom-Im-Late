# Google Play Delivery: App Bundles and Asset Packs

## Purpose

Explain how Google Play delivery affects the player's first download and later chapter downloads. This is a distribution choice, not a way to make content bytes disappear.

## Android App Bundle

An Android App Bundle (AAB) is an upload format from which Google Play generates optimized APKs for supported device configurations. The upload size is not identical to the exact device-specific compressed download or installed storage.

Measure the download estimate for representative device configurations using the Play Console and an actual release candidate.

## Play Asset Delivery

Google Play Asset Delivery (PAD) can distribute larger game assets in install-time, fast-follow or on-demand asset packs. This may improve initial installation experience when some chapters are not needed immediately.

## Full-game budget rule

The owner's preferred target concerns the complete planned game. If chapters 2–10 are delivered later, their bytes still count toward the cumulative download required to obtain the full game.

Report both:
- Initial installation/download.
- Per-pack download.
- Cumulative total when all planned content has been downloaded.
- Installed space after all content is installed.

## Offline behavior

A level whose content is in an on-demand pack is not playable offline until that pack has been downloaded and installed. The initial offline game must include all assets required for its available offline content.

## Decision status

AAB is the expected Google Play publishing path, but no asset-pack strategy has been selected. Do not implement PAD or Addressables pre-emptively. First measure a representative complete build and determine whether staged delivery is actually needed.

## Official documentation

- Android App Bundles: https://developer.android.com/guide/app-bundle/
- Play Asset Delivery: https://developer.android.com/guide/playcore/asset-delivery
- Android game-size optimization: https://developer.android.com/games/optimize/game-size
