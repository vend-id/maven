# VendID Maven repository

Android libraries of VendID, served as a static Maven repository on GitHub Pages:
`https://vend-id.github.io/maven`.

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven { url = uri("https://vend-id.github.io/maven") }
    }
}

// app/build.gradle.kts
dependencies {
    implementation("com.vendid:passport-sdk:0.3.2")
}
```

| Artifact | What it is |
|---|---|
| `com.vendid:passport-sdk` | Passport and ID card check: MRZ, NFC chip, state signature, face match, liveness |
| `at.vendid:age-engine` | The check engine (flows, stages, guidance), a dependency of the SDK |
| `com.vendid:jp2-android` | JPEG 2000 decoder (OpenJPEG, BSD-2), a dependency of the SDK for chip photos |

Sample app: https://github.com/vend-id/vendid-android-sample · Docs and API key: https://vend-id.com/sdk

## Releases

| Version | Date | What changed |
|---|---|---|
| `0.3.2` | 2026-12-12 | The SDK lights the scan itself: torch on the back camera, full-brightness screen on the front camera and in the face step when the light is poor; optional `VendIdVerify.setLowLightListener`; a read always reaches the chip step; a hint when glasses reflect during the head turn |
| `0.3.1` | 2026-12-12 | Switching the camera during a scan no longer crashes; `VendIdVerify.INVALID_API_KEY` for a key with a space inside or a control character; the phone's reader keeps nothing of a read |
| `0.3.0` | 2026-12-11 | One call (`VendIdVerify.Contract`), the API key is required for every run, anonymous scan count, no native crash on an emulator's GPU |
