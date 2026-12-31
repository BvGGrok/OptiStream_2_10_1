# Changelog

## v2.10.1

- Fixed the Android emergency card not displaying for records containing images. The desktop app now writes standard ZIP entries, and Android also reads previously created records.
- Show the emergency card immediately when opening a record, with clear trusted, unknown, unsigned, and tampering states.
- Improved the landscape layout and added a quick summary to the records list and received-record prompt.

## v2.10.0

- Added OptiMed medical records based on HL7 FHIR R4 International Patient Summary.
- Added a desktop editor, offline viewers with inline compressed images, and Android storage and one-button transmission.
- Full records use medical-only Argon2id and AES-256-GCM encryption. An optional unencrypted emergency card provides selected information for first responders.
- Existing encryption for other file types is unchanged.

## v2.9.1

- Removed live microphone and desktop audio, push-to-talk and the Voice tab, experimental Opus live mode, and Android Live Mic sending.
- Removed the Android microphone permission.
- Retained audio-file streaming unchanged.

## v2.9.0

- Added a separate Voice tab with push-to-talk sessions bundled into one recording, and an experimental Opus live mode. These features were removed in v2.9.1.

## v2.8.7

- Reduced Android signature-status overhead and separated signature checks from audio playback.
- Sent live signature data only in spare capacity and repeated it to improve delivery.

## v2.8.6

- Fixed the Windows desktop app stopping a livestream when the browser left fullscreen for a permission prompt, screen-share picker, or window switch.

## v2.8.5

- Moved Android signature verification into the background and reduced signature overhead for live audio.
- Added one-click fullscreen start for live audio and a fullscreen button for audio files.

## v2.8.4

- Consolidated Windows live microphone and desktop audio into the Safe Audio & Live tab and removed the separate legacy Live Microphone tab.

## v2.8.3

- Addressed signed audio streaming started from fullscreen and added fullscreen-start regression captures.

## v2.8.2

- Improved signed audio reception, introduced an initial four-second signature checkpoint followed by eight-second checkpoints, and preserved signing when audio loops restart.

## v2.8.1

- Improved Android recognition and display of signed files and Quick Text sent by the desktop app.

## v2.8.0

- Added optional Ed25519 + ML-DSA-65 sender signatures, key fingerprints, safety codes, and trusted senders.

## Earlier releases

- v2.0–v2.1: OVDS v2 optical core and performance improvements.
- v2.2–v2.3: Resumable Safe File and Safe Audio.
- v2.4–v2.4.3: Two-way acknowledgements, long-stream stability, and alignment guidance.
- v2.5–v2.5.3: Password and hybrid post-quantum encryption and visual key exchange.
- v2.6.0: Quick Text and multi-file bundles.
- v2.7.0–v2.7.1: Live microphone and desktop audio (later removed in v2.9.1).
