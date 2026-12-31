# Third-Party Notices

OptiStream is distributed under the [MIT License](LICENSE). The components below remain subject to their respective licenses.

| Component | Version | Use | License |
| --- | --- | --- | --- |
| [golang.org/x/crypto](https://pkg.go.dev/golang.org/x/crypto) | v0.62.0 | Go Argon2id and related cryptography | [BSD 3-Clause](licenses/golang-x-crypto-LICENSE.txt) |
| [golang.org/x/sys](https://pkg.go.dev/golang.org/x/sys) | v0.51.0 | Dependency of Go x/crypto | [BSD 3-Clause](licenses/golang-x-sys-LICENSE.txt) |
| [Go standard library and runtime](https://go.dev/) | 1.27+ | Included in compiled desktop binaries | [BSD 3-Clause](licenses/go-LICENSE.txt) |
| [Bouncy Castle](https://www.bouncycastle.org/) `bcprov-jdk18on` | 1.77 | Android Argon2id | [Bouncy Castle Licence (MIT-style)](licenses/bouncycastle-LICENSE.txt) |
| [hash-wasm](https://github.com/Daninet/hash-wasm) | 4.13.0 | Argon2id WebAssembly embedded in `medical/viewer/optimed-viewer.html` | [MIT](licenses/hash-wasm-LICENSE.txt) |
| AndroidX (Core, AppCompat, ConstraintLayout, Lifecycle, RecyclerView, CameraX) | See `android/app/build.gradle.kts` | Android UI and camera | Apache License 2.0 |
| Material Components for Android | 1.12.0 | Android UI | Apache License 2.0 |
| Kotlin standard library | 1.9.24 | Android runtime | Apache License 2.0 |
| JUnit | 4.13.2 | Android unit tests only | Eclipse Public License 1.0 |
| JSON-java (`org.json:json`) | 20240303 | Android unit tests only | Public Domain |
| NumPy, Pillow, cryptography, optional argon2-cffi | See `reference/requirements.txt` and README | Python reference dependencies; not bundled | BSD-3-Clause, MIT-CMU / HPND, Apache-2.0 / BSD-3-Clause, and MIT / CC0-1.0, respectively |

CameraX includes or depends on additional components; its package metadata also lists libyuv under a BSD license. The Apache License 2.0 is available at <https://www.apache.org/licenses/LICENSE-2.0>.

The ML-DSA-65 test data in `android/app/src/test/resources/nist_mldsa65_acvp.json` comes from NIST Automated Cryptographic Validation Protocol test vectors. OptiMed models its data on HL7 FHIR R4 International Patient Summary; no FHIR implementation library is bundled.

When distributing compiled binaries, retain the applicable third-party copyright and license notices.
