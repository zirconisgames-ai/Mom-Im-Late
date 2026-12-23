# Asset Pipeline and Catalogue Rules

## Production strategy

Create reusable, permanent prefabs before assembling full levels. The purpose is to build a consistent asset library and reuse the same prefabs across deterministic level layouts, not to duplicate complete levels or create one-off copies of common objects.

## Planned asset families

- Buildings: approximately 150 unique building designs were discussed as a long-term catalogue target; this is not a current delivery requirement.
- Roads: approximately 10 initial road types were discussed.
- Road components: straight segments, curves, intersections, roundabouts, sidewalks, crossings and related pieces.
- Environment props: shrubs, trees, fountains, lamps, signs, benches and obstacles.
- Collectibles: student card, daily book, transport card and an unresolved fourth item.
- Characters: protagonist and school gatekeeper.

## Naming conventions

Use stable descriptive names prefixed with `MIL_`. Examples:
- `MIL_Road_Straight_20`
- `MIL_Road_Straight_100`
- `MIL_Intersection_Cross`
- `MIL_Building_Residential_Apartment_01`

## Asset catalogue record

For each asset, record:
- Stable asset ID/name.
- Category and intended use.
- Dimensions and scale.
- Pivot/orientation conventions.
- Materials and color specifications.
- Collider/navigation behavior.
- LOD/performance notes where relevant.
- Source/provenance and license.
- Status: proposed, approved, in progress, implemented or tested.
- Prefab path once it exists.

## Reuse and integrity

- Reuse canonical prefabs rather than copying and renaming duplicates.
- Do not create redundant backup assets.
- Do not claim a catalogue item exists until its actual file/prefab is present.
- Track third-party asset licenses and attribution requirements before inclusion.
- Keep first-party generated assets clearly distinguishable from imported assets.
