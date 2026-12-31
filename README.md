# OptiStream v2.10.1 (OVDS v2 Hyper)

**OptiStream v2.10.1** is an open-source optical data transmission system (**OVDS v2 Hyper**) that sends files, text, audio files, and encrypted medical records from a standard display to a smartphone camera. It requires no Wi-Fi, Bluetooth, cellular connection, or cables.

A laptop displays error-corrected visual frames, and an Android app reads them with CameraX. The Android app can also send data to another phone. A typical real-world baseline is about **15 KB/s**, with higher throughput under ideal optical conditions.

> **Open-Source Release (v2.10.1):** Open-sourced by **Brant von Goble** ([BvGGrok](https://github.com/BvGGrok)) under the [MIT License](LICENSE). This release includes the protocol specification, Python reference implementation, desktop Go/Web sender, and Android app (Android versionCode 22). See the [changelog](CHANGELOG.md) for release history.

## Features

- **Safe File with resume:** Mode 2 uses GF(256) random linear network coding, per-generation CRC-32, and full-file SHA-256 verification. Persistent checkpoints let interrupted transfers resume, including after the app restarts. Legacy LT file transfer is also available.
- **Quick Text:** Send UTF-8 text for the receiver to display and copy.
- **Bundles:** Send multiple files or a folder as one `.optibundle.zip`. Receivers preserve relative directories and reject unsafe archive paths.
- **Safe Audio file streaming:** Load an audio file and stream it at its original pace with forward error correction, optional signing and encryption, fullscreen transmission, and automatic saving on the receiver. The older Legacy Mode 1 audio-file stream is also supported.
- **2-Way transfer:** Optional screen-to-screen acknowledgements (`ACK-48`) tell the sender which file data is missing. Phones can send files, text, and keys to each other.
- **Encryption:** Password encryption uses PBKDF2-HMAC-SHA256 (200,000 iterations) and AES-256 for regular files and audio. Hybrid post-quantum public-key encryption combines **X25519** and **ML-KEM-768** (NIST FIPS 203). Public keys can be exchanged optically or through `.optikey` files.
- **Sender signatures:** Optional dual **Ed25519 + ML-DSA-65** (NIST FIPS 204) signatures authenticate files, Quick Text, bundles, audio files, and medical records. Both signatures must verify. Receivers distinguish trusted senders, unknown senders, unsigned data, and invalid signatures.
- **OptiMed medical records:** Create a complete medical record based on HL7 FHIR R4 International Patient Summary in the desktop **Medical Record** editor. Attach a patient photo and compressed medical images, which appear inline beside the relevant entries. The full record is always encrypted with **Argon2id** (64 MiB, 3 iterations, parallelism 1) and **AES-256-GCM**, using a passphrase of at least 14 characters. An optional **open emergency card** makes user-selected basic information readable without a password. Android stores received records, displays them offline, and can retransmit a record with one button.

> **Hardware Note:** Two-way optical communication and visual key scanning work best phone-to-phone. For computers, one-way Safe File transfer and exported `.optikey` files are usually more reliable.

> **Removed features:** Live microphone and desktop audio, push-to-talk (including the Voice tab), experimental Opus live mode, and Android Live Mic sending were **removed in v2.9.1**. Audio streaming now means loading an audio file and sending it. Protocol sections 18 and 20 remain only as historical documentation.

## Transmission Modes

| Mode | ID | Purpose |
| --- | --- | --- |
| Legacy LT File | `0` | Fast file transfer with Luby Transform repair |
| Legacy Audio | `1` | Legacy audio-file streaming using IMA-ADPCM |
| Safe Transmit File | `2` | Resumable files, Quick Text, bundles, public keys, and OptiMed records; optional 2-Way ACKs |
| Safe Audio | `3` | Error-corrected audio-file streaming and receiver-side saving |

## Repository Layout

```text
optistream-v2.10.1-opensource/
├── README.md
├── LICENSE                 # MIT License
├── CHANGELOG.md
├── THIRD_PARTY_NOTICES.md
├── licenses/               # Third-party license texts
├── PROTOCOL_V2.md          # OVDS v2 Hyper protocol specification
├── windows/                # Desktop sender: Go server + embedded Web UI
│   ├── ovds2/              # Go codecs, encryption, signatures, and OptiMed
│   ├── web/                # Browser UI, JavaScript codecs, and tests
│   └── cmd/                # Go-to-Python optical crosscheck generators
├── android/                # Android CameraX receiver and optical sender (Kotlin / Gradle)
├── reference/              # Python reference implementation and shared test vectors
└── medical/                # OptiMed specification, schemas, Python reference, sample, and viewer
    ├── MEDICAL_RECORD_SPEC.md
    ├── schema/
    ├── reference/
    ├── sample/
    ├── viewer/optimed-viewer.html
    └── screenshots/
```

## OptiMed Medical Records

1. On the desktop app, open **Medical Record**. Enter the record, attach images, choose which fields to expose on the emergency card, and set a passphrase.
2. Load or create a signing identity in the **Keys** tab if you want the record signed.
3. Export the `.optimed` file or transmit it. On Android, received records are saved in the **Records** tab. The emergency card appears immediately; the full record requires the passphrase.
4. The standalone [offline viewer](medical/viewer/optimed-viewer.html) can also open `.optimed` files in a browser.

Try [the sample record](medical/sample/elena-vance-sample.optimed), or click **Load Sample** in the desktop editor or offline viewer. The sample contains a **fictional patient and synthetic images**. Its publicly documented **sample-only passphrase** is `Sample-Passphrase-2026!`. Do not reuse this passphrase or trust the sample signing identity for real records.

![Desktop medical record editor](medical/screenshots/windows-editor.webp)

![Offline medical record viewer](medical/screenshots/offline-viewer.webp)

<img src="medical/screenshots/android-emergency-card.webp" alt="Android emergency card" width="280">

## Quick Start: Build & Test

### 1. Python Reference Implementation

Requires Python 3.10+ with `numpy`, `pillow`, and `cryptography`:

```bash
cd reference
pip install -r requirements.txt

python3 test_safe_file2.py
python3 test_safe_audio2.py
python3 test_two_way2.py
python3 test_crypto25.py
python3 test_signatures28.py
python3 test_stress2.py
```

The OptiMed Python reference ([medical/reference/optimed.py](medical/reference/optimed.py)) additionally needs an Argon2id implementation: `pip install argon2-cffi`, `cryptography` 44 or later with Argon2id support, or Node.js 24+. To regenerate and verify the synthetic sample, run from the repository root:

```bash
python3 medical/sample/generate_sample.py
```

The generator validates the sample and overwrites the files in `medical/sample/`.

### 2. Desktop Sender (Go + Web UI)

Requires Go 1.27+ and, for the JavaScript tests, Node.js 18+.

```bash
cd windows

# Run Go unit, HTTP API, and cross-language vector tests
go test -count=1 ./...

# Verify JavaScript codec, Two-Way ACK, and webcam vision against shared test vectors
node web/verify_vectors_v2.js
node web/smoke_sha256_safe.js
node --check web/app.js
node --check web/ovds2.js
node --check web/medical.js

# Run locally (Windows / macOS / Linux)
go run .

# Cross-compile standalone Windows amd64 executable
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -ldflags="-s -w" -o release/optistream-v2-windows.exe .
```

On Windows PowerShell, set the cross-compilation variables with `$env:GOOS="windows"; $env:GOARCH="amd64"; $env:CGO_ENABLED="0"` and then run `go build -o release/optistream-v2-windows.exe .`.

Optional Go-to-Python optical crosscheck:

```bash
cd windows
go run ./cmd/crosscheck/ && python3 crosscheck_decode_v2.py
go run ./cmd/crosscheck_safe/ && python3 crosscheck_decode_safe_v2.py
```

### 3. Android App (Kotlin / Gradle)

Requires JDK 17 or later, Android SDK API 34, and Gradle 8.7+. Set `ANDROID_HOME`, or create `android/local.properties` containing `sdk.dir=/path/to/android-sdk`. Open `android/` in **Android Studio**, or build from the command line:

```bash
cd android

# Run JVM unit and cross-language vector tests (no keystore required)
gradle testDebugUnitTest

# Build debug APK (no keystore required)
gradle assembleDebug
```

The debug APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

A few Android replay tests use large development captures that are not included and are reported as skipped. To run your own captures, set `OPTISTREAM_V282_DEBUG_DIR`, `OPTISTREAM_V283_DEBUG_DIR`, `OPTISTREAM_CAPTURE_DIR`, or `OPTISTREAM_REAL_SCREENSHOT_PGM`; see the corresponding files in `android/app/src/test/`. The main shared tests can use an alternative vector directory through `OPTISTREAM_REFERENCE_DIR`.

#### Configuring Release Signing (Optional)

No Android keystore or signing password is included. Debug builds and unit tests work without one. To build a signed release APK, create your own keystore:

```bash
keytool -genkeypair -v -keystore my-release.jks -alias mykey -keyalg RSA -keysize 4096 -validity 10000
```

Then supply its details as environment variables:

```bash
export OPTISTREAM_KEYSTORE_PATH="/path/to/my-release.jks"
export OPTISTREAM_KEYSTORE_PASSWORD="your-store-password"
export OPTISTREAM_KEY_ALIAS="mykey"
export OPTISTREAM_KEY_PASSWORD="your-key-password"

cd android
gradle assembleRelease
```

Alternatively, create `android/keystore.properties`:

```properties
storeFile=/path/to/my-release.jks
storePassword=your-store-password
keyAlias=mykey
keyPassword=your-key-password
```

A relative `storeFile` is resolved from the `android/` directory. The same `OPTISTREAM_KEYSTORE_*` names can also be set as Gradle properties, for example in `~/.gradle/gradle.properties`. Environment variables take precedence, followed by `keystore.properties`, then Gradle properties. Keep your keystore and credentials out of version control; `.gitignore` excludes them. If no complete signing configuration is supplied, the release build is unsigned. An APK signed with your own key cannot update an installed APK signed with a different key.

## Security and Medical Disclaimer

- This software has not undergone an independent security audit. Optical transmissions can be recorded by anyone who can see the screen. Encrypt sensitive data with a long, unique passphrase, keep private keys and backups safe, and verify sender safety codes through a separate channel. There is no recovery mechanism if you lose a medical record passphrase.
- **The OptiMed emergency card is unencrypted.** Anyone who receives or records the transmission can read it. Include only information you are willing to disclose, or omit the emergency card entirely.
- OptiMed is intended for a **personal health record** that you control. It is **not a medical device**, is not FDA-cleared or CE-marked, and does not provide medical advice, diagnosis, or treatment. Keep records up to date and verify critical information with a qualified professional; do not rely on OptiStream as the sole source of information in an emergency.
- Medical images are **compressed and for reference only**, not for diagnosis. Use the original images and appropriate clinical equipment for diagnostic decisions.
- Organizations handling patient information are responsible for complying with applicable privacy laws, such as HIPAA.
- Test vectors and samples contain deliberately public test passwords and synthetic test keys. Never use them for real data.

## Contributing

Issues, forks, and pull requests are welcome through [BvGGrok's GitHub](https://github.com/BvGGrok).

## License

OptiStream is licensed under the [MIT License](LICENSE), Copyright (c) 2026 Brant von Goble. Third-party components remain under their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
