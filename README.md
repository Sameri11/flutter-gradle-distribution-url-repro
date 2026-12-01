# Flutter repro: false Java/Gradle incompatibility from a hyphenated Gradle distribution URL

This is a stock `flutter create --platforms=android` app (Flutter 3.50.1, Gradle 9.5.0) with only two changes:

1. `android/gradle/wrapper/gradle-wrapper.properties` points to Gradle's official GitHub release URL for the same distribution. `services.gradle.org` redirects to this same file:

   ```diff
   -distributionUrl=https\://services.gradle.org/distributions/gradle-9.5.0-all.zip
   +distributionUrl=https\://github.com/gradle/gradle-distributions/releases/download/v9.5.0/gradle-9.5.0-all.zip
   ```

2. `android/app/src/main/kotlin/com/example/repro_app/MainActivity.kt` contains a deliberate Kotlin compile error that has nothing to do with Java or Gradle versions:

   ```diff
   -class MainActivity : FlutterActivity()
   +class MainActivity : FlutterActivity() {
   +    val x: Int = "not an int"
   +}
   ```

## Reproduce

```sh
flutter build apk --debug
```

Gradle reports the Kotlin compile error. Flutter then replaces its usual failure message with:

```text
Gradle build failed due to Java/Gradle incompatibility.
The Java version used for the build is 21.0.4, which is incompatible with Gradle distributions/releases/download/v9.5.0/gradle.
```

`parseGradleVersionFromDistributionUrl` in `flutter_tools` splits the whole `distributionUrl` line on `-` and takes the second part. Because `gradle-distributions` contains a hyphen, it returns `distributions/releases/download/v9.5.0/gradle` instead of `9.5.0`. Since Flutter 3.47.0, every failed Gradle build runs a Java/Gradle compatibility check, and that check rejects the invalid version.

## Control

Restore the `services.gradle.org` URL and build again. The same compile error now ends with Flutter's ordinary message:

```text
Gradle task assembleDebug failed with exit code 1
```

## Environment

Flutter 3.50.1 (stable, `ae9b586f34`), Temurin JDK 21.0.4, Android SDK 37.0.0, macOS arm64.
