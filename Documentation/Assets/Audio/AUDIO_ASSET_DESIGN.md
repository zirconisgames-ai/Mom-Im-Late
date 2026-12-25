# Audio Asset Design

## Purpose
Define the content categories and reuse rules for game audio. Detailed codec and import settings are specified separately in the Android audio compression document.

## Current design status
The choice between continuous gameplay music and a more realistic city soundscape is unresolved. The owner has mentioned examples such as character footsteps/running, school bell, city ambience, gate/door and interaction sounds, possible gameplay music and character-specific voice lines for future skins/characters.

Do not treat these examples as a finalized audio list or assume music must play together with every environmental layer.

## Reuse
- Use shared footstep/foley sets where multiple characters have compatible movement.
- Reuse common interaction and ambience clips.
- Add character-specific voices only where the character design requires them.
- Avoid separate copies of the same audio clip under different filenames.
- Use loop points and variations intentionally to avoid repetitive ambience.
- Use audio mixers/groups to control ambience, music, character and UI independently.

## Offline requirement
All sound required for normal gameplay must be available locally once the game content is installed. No streaming server is required for the initial offline version.

## Ownership and rights
Track the source and license for every audio asset. Do not include third-party tracks or sound recordings without the required rights.

## Measurement
Record duration, channel count, sample rate, codec/bitrate, imported Unity size and measured Android build contribution. Compression settings are specified in [Audio Compression](../../Technical/Android/AUDIO_COMPRESSION.md).

## Open decisions
- Gameplay music versus realistic ambient soundscape, or a controlled combination.
- Final sound list for Chapter 2 Level 1.
- Number and duration of character voice lines.
- Whether future chapters have distinct music/ambience themes.
