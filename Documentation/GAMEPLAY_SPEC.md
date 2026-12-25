# Gameplay Specification

## Core loop

1. Start outside the apartment.
2. Choose a route through the urban maze.
3. Navigate roads, junctions, roundabouts, branches and dead ends.
4. Collect mandatory school-day items.
5. Reach the school gate before the deadline.
6. Evaluate completion, timing, objectives, mistakes and personal-best improvement.

## Time rules

- The in-game morning departure/gameplay start is **06:35**.
- A bus arrival time of **06:30** was specified as background schedule context; no moving bus is part of the initial implementation.
- School gate deadline: **07:55**.
- Arrival by **07:50** earns full time credit.
- Arrival at or after **07:55** is failure.
- The conversion between real-world minutes and gameplay time must be tested in Unity before it is finalized. Do not invent a time-scale conversion.

## Mandatory collectibles

The currently identified items are:
1. Student card.
2. Daily book (subject may vary by day; the book is the current visual reference target).
3. Public transport pass/card.
4. Fourth item: **UNRESOLVED**.

The owner has not finalized the fourth collectible. Do not silently choose one.

## Movement and controls — initial foundation

- Initial implementation target: normal running.
- No sprint in the first foundation.
- No jumping in the first foundation.
- The protagonist should visibly run, not walk.
- Player movement direction is controlled independently from the camera viewing direction.
- The movement joystick is positioned at the bottom-left of the landscape display.
- Exact acceleration, speed, turning response and collision tolerances remain to be tested.

## Camera control — latest owner direction

- The default camera starts from the elevated, downward-angled third-person composition shown in the gameplay references.
- The default camera height/elevation and downward tilt are fixed. The player cannot raise or lower the camera or change its vertical angle.
- Horizontal camera rotation is controlled manually by the player through a finger swipe on an unobstructed screen area.
- When the character turns left or right, the camera must **not automatically rotate to follow that turn**. The player chooses when and how to rotate the viewing direction by swiping.
- The camera may continue tracking the player's world position so the character remains framed, but its horizontal viewing direction must remain independent from character steering unless the player changes it with a swipe.
- Do not implement automatic recentering or auto-yaw as a response to character turns.
- Swipe sensitivity, rotation limits and exact gesture zones remain implementation parameters to be tested; do not change the fixed camera height or tilt.

## Display orientation

- Gameplay is designed exclusively for a phone held horizontally (landscape).
- All gameplay screenshots, mockups and reference renders must be landscape, preferably 16:9.
- Portrait/vertical gameplay framing is not an acceptable target.

## HUD layout — latest owner direction

The future landscape gameplay screen must include:

- **Bottom-left:** movement joystick.
- **Above the joystick:** a compact, readable minimap.
- **Top-left:** the current in-game time, small but clearly legible.
- **Directly below the current time:** the required-object list. Each uncollected object has an empty circle; each collected object has a filled circle.
- **Top-right:** school-bell/deadline time in yellow, compact but legible.
- **Farther right on the top edge:** a visible pause symbol/button that lets the player suspend the game and continue later.

Keep the HUD compact so it does not cover the road, protagonist or important intersections. Maintain clear spacing between the top-left time/objectives and the lower-left minimap/joystick. Do not add unapproved counters, coins, health bars, score widgets or extra action buttons.

This is the latest requested HUD and supersedes earlier reference-image notes that prohibited a minimap. Exact visual styling, pixel sizes, safe-area margins and interaction behavior must be validated on Android.

## Route design

- The environment is a structured 3D maze.
- The player begins outside the apartment and immediately chooses left or right.
- Roads should be narrow and logically connected.
- Use curved streets and roundabouts where appropriate rather than a rigid grid of only 90-degree corners.
- Wrong branches may end in dead ends requiring a turn back.
- Only one correct school approach is planned for the initial level.
- Buildings are both scenery and line-of-sight/navigation blockers.

## Scoring and results

- Score range: 0–10, considering objectives, time and mistakes.
- Stars: 1–10, based on improvement against the player's own personal best.
- XP is cosmetic only; no pay-to-win advantage.
- Exact scoring weights, thresholds, tie-breaking and first-run star rules remain unresolved.

## Explicitly out of initial scope

- Sprint and jump.
- Shops and monetization systems.
- Leaderboards.
- Procedural map generation.
- Interior exploration.
- Moving cars, buses, bicycles, trams or other traffic.
- Pedestrians or ambient NPC crowds.
- Complex random events.
- Multiple playable characters.

The only planned people in the initial level are the player character and the gatekeeper NPC at the school entrance.
