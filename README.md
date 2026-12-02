# Lingo Rider Android SDK

> Lingo Rider keeps its technical name `toterslokalise` in packages, modules, classes and settings.

The Android/Kotlin library implements Lingo Rider OTA protocol v1 for Android API
26+. It is distributed from this public GitHub repository through
[JitPack](https://jitpack.io), which builds each git tag.

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
  repositories {
    google()
    mavenCentral()
    maven("https://jitpack.io")
  }
}
```

Module `build.gradle.kts` (use the release tag, e.g. `1.3.0`):

```kotlin
implementation("com.github.toters-eng:toterslokalise-android:1.3.0")
```

Build status and logs: `https://jitpack.io/#toters-eng/toterslokalise-android`.

### Build-only namespaces

Namespaces marked **Build only** in Lingo Rider are left out of OTA releases.
Download them in your CI/CD pipeline (one `<namespace>.json` per namespace, from
`GET /api/v1/projects/{projectId}/translations?environment=production&namespace=<name>&format=json`;
ready-made Bitbucket and GitHub Actions steps are on the Developer Hub) and bundle them
with the app. Lookups fall back to these bundled strings.

Write the files to `src/main/assets/toterslokalise`, then:

```kotlin
val bundled = ExportedBundledTranslations.fromAssets(context.assets, "toterslokalise")
```

### Apps that read `strings.xml` (`R.string`)

For an app whose text lives in `strings.xml` exported from Lingo Rider, `androidString()`
returns a key's release text exactly as `Resources.getString()` would return it from the
export: `%s` / `%1$s` / `%d` placeholders, `&amp;` decoded, and the Android resource name
(`status_0`) accepted as the key. Put it in front of the app's own resources (a `Resources`
wrapper), passing the bundled text as `formatOf`:

```kotlin
val bundledText = resources.getString(id)
val text = client.androidString(
  key = resources.getResourceEntryName(id),
  namespaces = listOf("default", "Common"),
  formatOf = bundledText,
) ?: bundledText
```

With `formatOf`, release text that reads an argument the app does not pass, or reads it
as another kind (`%d` where the app passes `%s`), returns `null`, so `String.format()`
never throws. Plurals: `androidQuantityString(key, namespaces, quantity = "few", formatOf)`.

## Releasing

Releases are plain semantic-version git tags (`1.0.1`, no `v`). Merge to `main`,
then:

```bash
git tag 1.0.1
git push origin 1.0.1
```

The Release workflow runs the API check and the unit tests on the tag, creates the GitHub
release and asks JitPack to build the tag, so the version is ready before an app needs
it.

Every app pins a version, so a release must never break one that upgrades. The public API
is recorded in `toterslokalise/api/toterslokalise.api`, and `apiCheck` (in CI and on every
release) fails when it changes. Adding API is a minor release: run
`./gradlew :toterslokalise:apiDump` and commit the file. Changing or removing anything in it
breaks the apps that call it: don't, unless it is a major release agreed with every app.

Create one long-lived client:

```kotlin
val client = TotersLokaliseClient(
  TotersLokaliseConfiguration(
    baseUrl = URL("https://arcade.stage.toters-api.com/toters-lokalise/api"),
    token = "gl_sdk_your_public_read_token",
    projectId = "your-project-id",
    environment = "production",
    locale = "ar",
    cache = FileCacheAdapter(File(context.cacheDir, "toterslokalise")),
    bundled = AndroidResourcesBundledTranslations(
      context.resources,
      mapOf("common.welcome" to R.string.common_welcome),
    ),
  ),
)

lifecycleScope.launch { client.initialize() }

// Always synchronous: OTA memory → Android string resource → fallback → key.
val title = client.translation("welcome", namespace = "common", fallback = "Welcome")
```

For resource fallback, provide an explicit key-to-resource-ID map as shown. This
keeps resource references type-safe and visible to Android's resource shrinker.
`initialize()`, `refresh()`, and `setLocale()` are suspend functions. Lookup never
performs network or disk I/O.

The client verifies scope, protocol, origin, byte size, and SHA-256 before an
atomic cache replacement. Failures preserve last-known-good OTA content and
bundled resources. When the project turns OTA off in Lingo Rider, the server
answers HTTP 410 with code `ota_disabled`; `refresh()` then returns
`RefreshResult.Disabled`, removes the saved release for that locale, and lookups
use the bundled text until OTA is turned on and a later refresh downloads a
release. Custom `PersistentCacheAdapter`s can override `remove(key)`; the default
saves an empty value instead. The runnable `:sample` module is a configuration-driven Compose
demo with release status, supported-locale switching, search, namespace filtering,
explicit refresh, `LazyColumn` rendering, and RTL support.
