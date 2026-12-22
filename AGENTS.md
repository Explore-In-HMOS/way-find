# Way Find App

HarmonyOS smart watch waypoint finder. The main screen is a Canvas radar that rotates with the travel direction (N/E/S/W marks) and plots saved waypoints by bearing and distance from the current GPS position; tapping a dot selects it, and speed (smoothed over 5 fixes), altitude and bearing come from continuous location updates. A second page manages waypoints (name, 3-letter tag, coordinates typed in or taken from the current location) in an `ArcList`; they are saved locally. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`; `syscap.json` adds `SystemCapability.Location.Location.Core` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `routerMap` (`route_map.json`), Canvas 2D drawing |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Location Kit (`geoLocationManager`, also imported as `@ohos.geoLocationManager`), ArkData (`@ohos.data.preferences`), ArkUI (`ArcList` from `@ohos.arkui.ArcList`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit, Performance Analysis Kit, Core File Kit (backup ability only); Notification Kit and `wantAgent` are imported in `EntryAbility.ets` but unused |
| Permissions | `ohos.permission.LOCATION`, `ohos.permission.APPROXIMATELY_LOCATION` (both `inuse`, requested at runtime after `loadContent`) |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `entryability/EntryAbility.ets` | Loads `pages/MainPage`, stores the UI context in `AppStorage('context')` and `MyContext`, requests the location permissions |
| `pages/MainPage.ets` | Entry page: empty `Navigation` that pushes `indexPage` on appear |
| `pages/Index.ets` | Radar page (`IndexPageBuilder`): `locationChange` subscription (interval 1 s, `NAVIGATION` scenario), Canvas drawing, touch selection |
| `pages/WaypointPage.ets` | Waypoint list, add (with "Use Current" via `getCurrentLocation`) and delete |
| `common/WaypointStore.ets` | `Waypoint` type; load/save as JSON under key `waypoints` in preferences file `waypoints_prefs` |
| `common/LocationUtils.ets` | `calculateBearing` and haversine `calcDistance` (meters) |
| `entry/src/main/resources/rawfile/svgviewer-output.svg` | Button icon that opens the waypoint page |
| `entry/src/main/resources/base/profile/route_map.json` | Destinations `indexPage` and `waypointPage` |

## Gotchas

- The radar rotates by `location.direction` (course over ground), not a compass sensor; it is only meaningful while moving.
- `Index.ets` subscribes to `locationChange` in `aboutToAppear` and never calls `off`; add an unsubscribe in `aboutToDisappear` when touching tracking.
- `WaypointPage.getCurrentLocation` reads `loc.latitude` before checking `err`, so a location failure throws.
- Location needs a real watch with GPS (or a location mock on the emulator).

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (README: 6.0.0.828); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch, grant location, then go outdoors. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Keep `requestPermissions` in `module.json5` and the runtime list in `EntryAbility.ets` in sync.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
