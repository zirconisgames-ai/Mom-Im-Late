# Android Audio Compression

## Purpose

Control the size and runtime memory of music, ambience, voice and effects while preserving acceptable sound quality.

## Audio categories

- Music: potentially continuous gameplay tracks; final music-versus-ambient-soundscape direction is unresolved.
- Character movement: footsteps, running and foley.
- Environment: city ambience and school bell.
- Interactions: gate, doors, pickups and interface effects.
- Voices: character-specific lines if/when those characters are produced.

## Import strategy

Choose Unity import/load settings according to the purpose:
- Short, frequently used sound effects may need fast playback and low latency.
- Long music/ambience tracks can use compressed streaming or compressed-in-memory strategies depending on device performance and memory.
- Voice clips should use appropriate mono/stereo settings and quality.
- Avoid loading all future chapter audio or every character voice into memory at once if only a subset is needed.

Exact Unity settings must be tested in the current project and on Android; do not prescribe a single codec/quality value for all clips.

## Reuse

- One common footstep/foley clip may serve multiple characters when the sound is suitable.
- Do not duplicate the same audio file under multiple names.
- Keep truly unique voice clips only for characters that need them.
- Use audio mixer groups to separate music, ambience, character, effects and UI.

## Rights

Record the source, license and attribution for every third-party audio asset. Do not ship tracks or recordings without the required rights.

## Measurement

For each clip record duration, channels, sample rate, imported Unity size, load type, compression format/quality, runtime memory behavior and contribution to the Android build. Compare listening quality on device, not only in the editor.

## Unresolved design

The owner has not chosen between gameplay music, realistic city soundscape or a mixture. Do not treat either option as final until the owner decides.
