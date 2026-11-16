# Setup: depending on AbyssCore

## Gradle

AbyssCore is published to Maven Local. In AbyssCore's folder, run:

```
.\gradlew publishToMavenLocal
```

**NeoForge 1.21.1** (ModDevGradle / NeoGradle):

```groovy
repositories {
    mavenLocal()
}

dependencies {
    implementation "com.gugas749:abysscore-neoforge-1.21.1:0.2.0"
}
```

**Forge 1.20.1** (ForgeGradle). The published jar uses SRG names, like every Forge 1.20.1 mod jar, so it **must** go
through `fg.deobf`:

```groovy
repositories {
    mavenLocal()
}

dependencies {
    implementation fg.deobf("com.gugas749:abysscore-forge-1.20.1:0.2.0")
}
```

> The old coordinates `com.gugas749:AbyssCore:0.0.5` and JitPack `com.github.Gugas749:AbyssCore-Remake` point to the
> old single-loader code, which is no longer updated. Don't use them.

AbyssCore needs **GeckoLib** at runtime. If you use the GeckoLib classes ([section 15](GeckoLib)), add GeckoLib to
your own build too.

## mods.toml

**NeoForge 1.21.1** - `META-INF/neoforge.mods.toml`:

```toml
[[dependencies.mymod]]
    modId = "abysscore"
    type = "required"
    versionRange = "[0.2.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

**Forge 1.20.1** - `META-INF/mods.toml`:

```toml
[[dependencies.mymod]]
    modId = "abysscore"
    mandatory = true
    versionRange = "[0.2.0,)"
    ordering = "AFTER"
    side = "BOTH"
```

`side = "BOTH"` matters because AbyssCore has client parts (HUD, screens, overlays, VFX, cinematics, sky, weather,
voices). Require `[0.2.0,)` if you use VFX, cinematics, sky, weather or voices; `[0.1.1,)` is enough for the HUD API and
`[0.1.0,)` for everything older. Server and client must also run
the **same AbyssCore version**: AbyssCore's own network channel refuses to connect when the protocol differs.
