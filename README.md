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
    implementation("com.vendid:passport-sdk:0.1.0")
}
```

| Artifact | What it is |
|---|---|
| `com.vendid:passport-sdk` | Passport and ID card check: MRZ, NFC chip, state signature, face match, liveness |
| `com.vendid:jp2-android` | JPEG 2000 decoder (OpenJPEG, BSD-2), a dependency of the SDK for chip photos |

Sample app: https://github.com/vend-id/vendid-android-sample · Docs and API key: https://vend-id.com/sdk
