# Asset Pipeline and Catalogue Rules

## Production objective

Build a reusable, permanent 3D asset library before assembling the first full level. Assets should be created and organized in Blender 5.3.1, then exported/imported into Unity for runtime use. Reuse canonical assets rather than recreating or duplicating common objects.

## Initial building target

The initial target is **at least 11 distinct urban building types**. This is a minimum first collection, not the final catalogue limit.

Five concept types currently form the starting set:
1. MIL_Building_Residential_Apartment_01
2. MIL_Building_Commercial_Bakery_01
3. MIL_Building_Commercial_Bookshop_01
4. MIL_Building_Commercial_Cafe_Corner_01
5. MIL_Building_Residential_Apartment_02

The four additional building designs shown in the owner-reviewed five-page PDF are approved as visual concepts. They are not yet confirmed as Blender source models, FBX exports or Unity prefabs.

Six more visually distinct urban building types are to be proposed for owner review. The school is a separate special building and is not included in the 11 urban types. Approximately 200 building types is a long-term aspiration, not a current delivery requirement.

## Architectural design guidance

- Buildings should be tall.
- Facade length may vary substantially; some buildings may be long.
- Avoid excessive building depth in general, but do not impose an arbitrary universal depth limit.
- Preserve the approved colorful stylized 3D cartoon visual family.
- Designers should propose sensible dimensions and structural variations. The owner reviews the designs; provisional examples are not binding specifications.
- The Corner Café concept at 5 × 5 m is accepted.
- Keep the Apartment 01 reference distinct from new designs; do not silently alter its approved color or other binding details.

## Road asset family

Produce the road kit after the initial building set. Road modules should include carriageway and sidewalks integrated where practical. Designers propose the module dimensions and a useful variety, potentially including:
- Straight segments of multiple lengths.
- Curved segments.
- T-junctions and four-way junctions.
- Roundabouts.
- Dead-end/cul-de-sac pieces.
- Other modules justified by the level-building workflow.

Specific dimensions, road widths, sidewalk widths and catalogue size are design proposals until approved by the owner. Do not assume a provisional example such as a 2 m short segment is a fixed requirement.

## Other planned asset families

- Special buildings: school and related school-ground elements.
- Environment props: trees, shrubs, lamps, hydrants, benches, bins, signs, fountains and obstacles. These are lower priority than the initial buildings and road kit.
- Collectibles: student card, daily book and transport card; fourth item unresolved.
- Characters: temporary 1.70 m scale dummy first; final protagonist model, rig and animations later; school gatekeeper.

## Blender Asset Browser workflow

The owner selected Blender Asset Browser for browsing and placing reusable assets. The workflow must be demonstrated with at least one real test asset before marking the library pipeline implemented.

A separate reusable asset-library .blend and level-assembly .blend are the proposed working arrangement. Keep linked/reusable source geometry where practical and avoid needless duplication. Actual paths and linking strategy are to be confirmed through the test.

## Naming and catalogue record

Use stable descriptive names prefixed with MIL_. Examples:
- MIL_Road_Straight_Short
- MIL_Road_Straight_Medium
- MIL_Intersection_Cross
- MIL_Building_Residential_Apartment_01

Avoid baking unapproved dimensions into names. Each asset record should include:
- Stable asset ID/name.
- Category and intended use.
- Dimensions and scale.
- Pivot/orientation conventions.
- Materials and color specifications.
- Collider/collision notes for Unity.
- Triangle count and LOD/performance notes where relevant.
- Source/provenance and license.
- Status: proposed, approved, in progress, modeled, exported, imported or tested.
- Blender source path and Unity import/prefab path when they exist.

## Export and validation

For each approved asset, provide editable Blender source and a Unity-compatible export (FBX unless a better justified format is approved). Preserve scale, orientation, object names, material assignments and collection organization where possible.

Test actual Blender-to-Unity import before scaling up production. Record triangle count, material count, texture use, dimensions and validation status. Do not claim an asset is Unity-ready until it has been imported and checked.

## Reuse and integrity

- Reuse canonical assets rather than creating duplicate renamed copies.
- Do not create redundant backup assets.
- Do not claim a catalogue item exists until its actual source file is present.
- Track third-party licenses and attribution before inclusion.
- Keep first-party generated assets distinguishable from imported assets.
