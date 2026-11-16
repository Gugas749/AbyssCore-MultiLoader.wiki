# Limitations, troubleshooting and changelog

## Limitations (by design)

| Limitation | What to do |
|---|---|
| A client only knows **its own** synced attachment values (and corruption). | Send other players' data with your own packet (`sendToTracking`). |
| Continuous effects are not saved. | Register them again on login or when your condition is checked. |
| `scaleWithAmplifier()` only affects `bindEffect` overlays. It isn't sent with `show(...)`, `bindDamageType` or packets. | For manual overlays, choose the alpha yourself. |
| `AbyssPanelScreen` always shows the **STAFF** badge in its header, even with `requiredLevel()` = `PLAYER`. | Draw a plain `Screen` with `AbyssDraw` + widgets if that matters for a player-facing screen. |
| GeckoLib base classes differ per jar. | One source tree per loader for GeckoLib code ([§15](GeckoLib)). |
| No Fabric build. | |
| VFX use their own core shaders and draw after particles. They were not tested with shader packs (Iris/OptiFine). | Keep gameplay information out of effects; treat them as decoration. |
| Cinematic camera elements only move the camera of the **focus** player. | Send everyone else a cinematic with screen layers / shake only (the same object works). |
| The sky API only colours dimensions with a normal sky (Overworld-like). | The Nether and the End keep their look. |

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `IllegalStateException: Duplicate AbyssSyncedAttachment id` | `register(...)` ran twice for the same id, e.g. a non-static field, or two mods using the same namespace and name. |
| Synced value always reads the default on the client | Reading another player (only yours is synced), the value was changed with `setSilently` and never synced, or the attachment was registered too late (not during mod construction). |
| Client disconnects with a network or protocol mismatch | Different mod or AbyssCore versions on the two sides, or packets added in a different order. Bump your channel version. |
| Packet handler crashes the dedicated server with `NoClassDefFoundError: net/minecraft/client/...` | A client class is referenced outside the `() -> Handler::method` supplier. |
| `getHolderOrThrow` / "Missing key" when building a damage source | The damage type JSON is missing from `data/<ns>/damage_type/`, or the path doesn't match the key. |
| Death message shows `death.attack.mymod.curse` | Missing lang key. The key is `death.attack.` + the type's `message_id`. |
| Effect overlay never shows | `bindEffect` only ran on the server, or (Forge) the effect id/holder doesn't match the effect the player has. |
| `.requires(...)` on `literal("abysscore")` does nothing | Brigadier keeps only the first requirement. Put it on your sub-literal ([§13](Commands)). |
| Screen opened from a chat command closes instantly | Open it with `Minecraft.getInstance().tell(() -> setScreen(...))` ([§14.8](GUI-Toolkit#148-opening-screens-three-common-ways)). |
| `/abysscore vfx` or a custom effect shows nothing | The log says "Failed to load the VFX shaders" (a resource pack replaced them), or a custom type is not registered on the client ("Unknown VFX type"). |
| Cinematic camera doesn't orbit | The cinematic has no `focus`, or the viewer isn't the focus player (they only get screen layers, shake and FOV). |
| Sky doesn't change | The dimension has no normal sky, a personal sky is on top of the dimension sky, or `strength` is 0. |
| Tab loses typed text on resize | State kept only in widgets. Keep it in tab fields ([§14.2](GUI-Toolkit#142-tabs---abysstab-and-tabcontext)). |

## Changelog (API changes after 0.1.0)

**0.2.0** - require `[0.2.0,)` if you use any of this. Nothing from 0.1.x was removed or changed, so older mods keep
working; the network protocol changed, so client and server must both run 0.2.0.

- **VFX (new):** `api.vfx` - `AbyssVfx` (builder, one-liners, flags), `VfxType` (18 built-in effects), `VfxSpec`,
  `VfxPacket`; `api.vfx.client` - `AbyssVfxClient` (registry for your own types, client-only spawn), `VfxInstance`,
  `VfxCanvas`, `VfxRenderTypes`, `VfxShaders`, effects in `api.vfx.client.effects`. Core shaders
  `abysscore:abyss_band/field/void/glow` ([§10](VFX)).
- **Cinematics (new):** `api.cinematic` - `AbyssCinematic` (+ its element records), `AbyssCinematics` (play, stop,
  `playNear`, `quake`, `schedule`), `Keyframes`, `Ease`, `CinematicText`, `CinematicPacket`;
  `api.cinematic.client.AbyssCinematicsClient` ([§11](Cinematics)).
- **Sky (new):** `api.sky` - `AbyssSky` (personal / dimension skies, presets, `config/abysscore/abysscore_sky.json`),
  `AbyssSkySpec`, `SkyPacket`; `api.sky.client.AbyssSkyClient`. Staff: `/abysscore sky ...` and the sky panel
  ([§12](Sky)).
- **Weather (new):** `api.weather` - `AbyssWeather`, `AbyssWeatherSettings`, `WeatherSyncPacket`; client
  `api.weather.client.AbyssWeatherClient` ([§12](Sky)). Weather tab in the AbyssCore menu, `/abysscore weather ...`.
- **Voices (new):** `api.voices` - `AbyssVoices`, `AbyssVoiceSpec`, `VoicePacket`; client
  `api.voices.client.AbyssVoicesClient` ([§9](Screen-Overlays)). Voices tab in the AbyssCore menu, `/abysscore voices ...`.
- **GUI:** `AbyssDraw.gradientH`, `vignette`, `mix`; `AbyssPanelScreen.backgroundDim()`; `AbyssTab.renderAfter`.
- **Corruption:** the HUD bar uses new ribbon art (`abysscore:textures/gui/corruption_bar.png`, now 384 × 96:
  empty on top, full below, with a soft fill edge) and hides during cinematics. The API is unchanged.
- **Commands:** `/abysscore vfx`, `/abysscore cinematic demo|stop|quake`, `/abysscore sky ...`,
  `/abysscore weather ...`, `/abysscore voices ...` (ADMIN).
  `/abysscore reload` also reloads the sky file.

**0.1.1** - these shipped in **0.1.1**. If your mod uses them, require `[0.1.1,)` in `mods.toml`. Everything from 0.1.0 still
exists with the same signatures, so mods built against 0.1.0 keep working.

- **GUI - movable HUDs (new):** `api.gui.hud` - `AbyssHud`, `AbyssHudElement`, `HudSetting`, `HudEditorScreen`,
  `HudPlacement`, `HudAnchor`, `HudPositioning`, `HudBounds`, `HudBox`, `HudLayoutMath`: a shared HUD layout editor
  with a gear/settings popup per element ([§14.9](GUI-Toolkit#149-movable-huds---abysshud-since-011)). New lang keys
  `gui.abysscore.hud.*`.

- **Damage:** `abysscore:corruption_damage` and `abysscore:test_damage` are now shipped as data, so
  `AbyssDamageSources.corruption(level)` works (it used to throw "missing key"). The death message lang keys were
  renamed to `death.attack.abysscore.corruption_damage(.player)`, so they match the type's `message_id`.
- **Damage:** new public `AbyssDamageSources.source(key, level)`, `source(key, level, attacker)`,
  `source(key, level, directEntity, causingEntity)` and `corruption(level, attacker)`.
- **Synced attachments:** on the client, `get(player)` returns the default for players other than the local one
  (it used to return the local player's value for everyone).
- **Permissions:** `sourceHas` lets non-player sources with permission level 2 through (console, command blocks,
  functions). It used to always return `false` for them.
- **Continuous effects:** registering an effect type again replaces the old instance (it used to add a duplicate).
  Short effects refresh at half their duration instead of every tick, infinite effects are no longer re-applied every
  tick, and non-player entities are forgotten when they die or are removed. New `hasContinuousEffect` and
  `getContinuousEffects`.
- **Overlays:** new `bindEffect(ResourceLocation, spec)`, `bindEffect(MobEffect, spec)` and `unbindEffect(id)`,
  so Forge 1.20.1 no longer needs holders.
- **GUI:** `AbyssDraw.sprite` / `nineSlice` and `AbyssIconButton` accept your own texture.
- **Lang:** fixed `message.abysscore.permission.grant`, whose `%b` placeholder broke the message.
