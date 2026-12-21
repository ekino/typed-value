# Typed-Value v1.5.5

Patch release with Jackson and Spring dependency updates.

## What's Changed

### Dependencies
- Jackson 3.3.0 → 3.3.1 (`jackson-databind`, `jackson-module-kotlin`; runtime dependencies of `typed-value-jackson`) (#179)
- Spring group (#178), compile-only and test dependencies, now built and tested against:
  - Spring Framework 7.1.0 → 7.1.1
  - Spring Boot 4.2.0 → 4.2.1
  - Spring Data JPA 4.2.0 → 4.2.1, Spring Data Elasticsearch 6.2.0 → 6.2.1

## Installation

### Using the BOM (recommended)
```kotlin
dependencies {
    implementation(platform("com.ekino.oss:typed-value-bom:1.5.5"))
    implementation("com.ekino.oss:typed-value-core")
    implementation("com.ekino.oss:typed-value-jackson")
    implementation("com.ekino.oss:typed-value-spring")
    implementation("com.ekino.oss:typed-value-hibernate")
}
```

### Without the BOM
```kotlin
implementation("com.ekino.oss:typed-value-core:1.5.5")
implementation("com.ekino.oss:typed-value-jackson:1.5.5")
implementation("com.ekino.oss:typed-value-spring:1.5.5")
implementation("com.ekino.oss:typed-value-hibernate:1.5.5")
```

## Links
- [Documentation](https://ekino.github.io/typed-value/)
- [GitHub](https://github.com/ekino/typed-value)
- [Maven Central](https://central.sonatype.com/search?q=com.ekino.oss.typed-value)
- [Full Changelog](https://github.com/ekino/typed-value/compare/v1.5.4...v1.5.5)
