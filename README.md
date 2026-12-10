# Theatron Extension SDK

SDK and Gradle plugin sources for Kotlin extensions that run on Theatron for Paper.
The [extension starter](https://github.com/theatronmc/extension-template) shows how
to build a JAR and install it in `plugins/Theatron/extensions/local/`.

## Build and check the SDK

Use JDK 21.

```sh
cd apps/plugin
./gradlew check
```

The Gradle group is `com.apeyron.theatron`. The plugin ID is
`com.apeyron.theatron.extension`. Use the starter to resolve the
SDK version supported by your Theatron installation.

Copyright 2026 Apeyron S.r.l.

Licensed under [Apache-2.0](LICENSE).
