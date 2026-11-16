# AbyssCore API - Developer Guide

> AbyssCore **0.2.0** · NeoForge 1.21.1 (main) · Forge 1.20.1 · package `com.gugas749.abysscore.api`

This is the full reference for mods that build on AbyssCore. Every public class under
`com.gugas749.abysscore.api` is covered here, with examples.

**New in 0.2.0:** a 3D [VFX engine](VFX), [cinematics](Cinematics) (camera + screen timelines) and
[sky colours](Sky) with a staff panel (from AbyssOrigins), [weather rules](Sky#weather---abyssweather) (no rain,
no clouds, no lightning...) and [screen voices](Screen-Overlays#voices---abyssvoices-screen-whispers) (AbyssMagic's whispers), all on
both loaders and with tabs in the AbyssCore menu. The corruption HUD bar has a new look.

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
3. [Permissions](Permissions) - `AbyssPermissionHandler`, `AbyssPermissionLevel`, `AbyssClientPermission`
4. [Networking](Networking) - `AbyssNetworking`, `AbyssChannel`, `AbyssPacketCodec`, `AbyssPacketRegistrar`, `AbyssPacketContext`
5. [Synced player data](Synced-Player-Data) - `AbyssSyncedAttachment`
6. [Corruption](Corruption) - `AbyssCorruption`, `CorruptionData`
7. [Damage](Damage) - `AbyssDamage`, `AbyssDamageSources`, `AbyssDamageTypes`, `DamageTypeBuilder`
8. [Continuous effects](Continuous-Effects) - `AbyssEffectHandler`
9. [Screen overlays](Screen-Overlays) - `AbyssScreenOverlay`, `AbyssOverlaySpec`, `AbyssVoices` (screen whispers)
10. [VFX: 3D effects](VFX) - `AbyssVfx`, `VfxType`, `VfxSpec`, `AbyssVfxClient`, `VfxInstance`, `VfxCanvas`
11. [Cinematics](Cinematics) - `AbyssCinematic`, `AbyssCinematics`, `Keyframes`, `Ease`, `CinematicText`, `AbyssCinematicsClient`
12. [Sky](Sky) - `AbyssSky`, `AbyssSkySpec`, `AbyssSkyClient`, the sky panel and `/abysscore sky`; weather (`AbyssWeather`)
13. [Commands](Commands) - `AbyssCommand`, `AbyssCommandRegistrar`
14. [GUI toolkit](GUI-Toolkit) - screens, tabs, widgets, layout, dialogs, drawing, theme, movable HUDs
15. [GeckoLib](GeckoLib) - `AbyssGeoItem`, `AbyssGeoEntity`, `AbyssGeoBase`
16. [Outside the API package: vanish and config queries](Vanish-and-Config-Queries)
17. [Complete example: a mana mod](Example-Mana-Mod)
18. [Limitations, troubleshooting and changelog](Limitations-Troubleshooting-and-Changelog)
19. [Quick reference](Quick-Reference)
