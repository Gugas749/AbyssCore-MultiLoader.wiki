# AbyssCore API — Developer Guide

> AbyssCore **0.1.0** · NeoForge 1.21.1 (main) · Forge 1.20.1 · package `com.gugas749.abysscore.api`

This is the full reference for mods that build on AbyssCore. Every public class under
`com.gugas749.abysscore.api` is covered here, with examples.

**The main idea:** AbyssCore provides the *mechanism* (storage, syncing, packets, drawing, permission checks), and
**your mod decides the policy**: the numbers, the triggers, what things do.

The API is **the same source code on NeoForge 1.21.1 and Forge 1.20.1**. The only exceptions are GeckoLib (its
packages differ per version, see [GeckoLib](GeckoLib)) and a few vanilla types that changed between versions,
which are called out where they matter. Examples are written for NeoForge 1.21.1, and Forge differences are marked
**Forge 1.20.1:**.

---

## Contents

1. [Setup: depending on AbyssCore](Setup)
2. [Sides, threads and lifecycle: read this first](Sides-Threads-and-Lifecycle)
3. [Permissions](Permissions) — `AbyssPermissionHandler`, `AbyssPermissionLevel`, `AbyssClientPermission`
4. [Networking](Networking) — `AbyssNetworking`, `AbyssChannel`, `AbyssPacketCodec`, `AbyssPacketRegistrar`, `AbyssPacketContext`
5. [Synced player data](Synced-Player-Data) — `AbyssSyncedAttachment`
6. [Corruption](Corruption) — `AbyssCorruption`, `CorruptionData`
7. [Damage](Damage) — `AbyssDamage`, `AbyssDamageSources`, `AbyssDamageTypes`, `DamageTypeBuilder`
8. [Continuous effects](Continuous-Effects) — `AbyssEffectHandler`
9. [Screen overlays](Screen-Overlays) — `AbyssScreenOverlay`, `AbyssOverlaySpec`
10. [Commands](Commands) — `AbyssCommand`, `AbyssCommandRegistrar`
11. [GUI toolkit](GUI-Toolkit) — screens, tabs, widgets, layout, dialogs, drawing, theme
12. [GeckoLib](GeckoLib) — `AbyssGeoItem`, `AbyssGeoEntity`, `AbyssGeoBase`
13. [Outside the API package: vanish and config queries](Vanish-and-Config-Queries)
14. [Complete example: a mana mod](Example-Mana-Mod)
15. [Limitations, troubleshooting and changelog](Limitations-Troubleshooting-and-Changelog)
16. [Quick reference](Quick-Reference)
