# Typed-Value v1.5.4

Patch release with a Kotlin 2.5.0 upgrade, an npm license metadata fix, dependency updates and build maintenance.

## What's Changed

### Bug Fixes
- npm package `@ekino/typed-value` now declares the MIT license in its `package.json` (it wrongly declared Apache-2.0) (#173)

### Dependencies
- Kotlin 2.4.21 → 2.5.0 (deprecated `js(IR)` replaced with `js()`) (#170)
- Hibernate ORM core 7.4.17.Final → 7.4.18.Final (#174)
- MockK 1.14.12 → 1.14.13 (#172)
- Datafaker 2.7.0 → 3.0.0 (test-only) (#168)

### Build & Infrastructure
- detekt 1.23.8 → 2.0.0-alpha.8, so the build runs on JDK 25 (#165, #176)
- Gradle wrapper 9.9.2 → 9.9.4 (#169, #175)
- Spotless (`com.diffplug.spotless`) 8.11.0 → 8.12.0 (#166)

## Installation

### Using the BOM (recommended)
```kotlin
dependencies {
    implementation(platform("com.ekino.oss:typed-value-bom:1.5.4"))
    implementation("com.ekino.oss:typed-value-core")
    implementation("com.ekino.oss:typed-value-jackson")
    implementation("com.ekino.oss:typed-value-spring")
    implementation("com.ekino.oss:typed-value-hibernate")
}
```

### Without the BOM
```kotlin
implementation("com.ekino.oss:typed-value-core:1.5.4")
implementation("com.ekino.oss:typed-value-jackson:1.5.4")
implementation("com.ekino.oss:typed-value-spring:1.5.4")
implementation("com.ekino.oss:typed-value-hibernate:1.5.4")
```

## Links
- [Documentation](https://ekino.github.io/typed-value/)
- [GitHub](https://github.com/ekino/typed-value)
- [Maven Central](https://central.sonatype.com/search?q=com.ekino.oss.typed-value)
- [Full Changelog](https://github.com/ekino/typed-value/compare/v1.5.3...v1.5.4)
