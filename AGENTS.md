# Fall Detector

HarmonyOS smart watch app that watches the accelerometer and gyroscope for a fall pattern: an impact (acceleration magnitude above a threshold), an orientation change (gyroscope magnitude above a threshold), then a period without movement. A detected fall is stored, plays an alert haptic and opens an alert page. The home page starts and stops monitoring and shows live sensor values; a history page lists and clears stored events; a settings page tunes the thresholds and toggles a mock sensor mode that simulates falls. Strings exist in English and Turkish; the lists scroll with the digital crown. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a route map (`Home`, `History`, `Settings`, `Alert`) |
| SDK | HarmonyOS 6.0.0(20), target and compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor` ACCELEROMETER and GYROSCOPE at 100 ms, `vibrator` presets and timed vibration), ArkData (`relationalStore`, `preferences`), Crypto Architecture Kit (`cryptoFramework.createRandom` for mock data), ArkUI (`onDigitalCrown`) |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE`, `ohos.permission.VIBRATE` |
| Third-party packages | None |
| Languages | `resources/en_US`, `resources/tr_TR`, plus `dark` colors |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, pushes `Home` on start |
| `entry/src/main/ets/pages/HomePage.ets` | Start/stop, live values, mock-fall button, links to History and Settings; wires sensors to the detection engine |
| `entry/src/main/ets/pages/AlertPage.ets` | Fall alert with acceleration and gyroscope peaks |
| `entry/src/main/ets/pages/HistoryPage.ets` | Stored events, clear all |
| `entry/src/main/ets/pages/SettingsPage.ets` | Sliders for impact (10–40), gyro (1–10) and immobile time (300–2500 ms), mock toggle |
| `entry/src/main/ets/services/DetectionEngine.ets` | Impact + orientation change + immobility state machine (`detectionEngine` singleton) |
| `entry/src/main/ets/services/SensorService.ets` | Real sensor subscription or mock generator (100 ms tick, automatic mock fall every 8 s) |
| `entry/src/main/ets/services/HapticService.ets` | Click, state change and alert vibrations |
| `entry/src/main/ets/store/FallStore.ets` | `FallDetector.db` table `fall_events`; Preferences `fall_prefs` for config and `mockEnabled` |
| `entry/src/main/resources/base/profile/route_map.json` | Navigation routes |

## How detection works

- Defaults (`DEFAULT_CONFIG` in `FallStore.ets`): `impactThreshold` 22, `gyroThreshold` 4.5, `immobileTimeMs` 1200, `immobileAcc` 1.3, `immobileGyro` 0.6. Only the first three are editable in Settings.
- Mock mode is on by default (`mockEnabled` defaults to `true`), and `HomePage` enables the automatic mock fall on every start, so a fresh install reports a fall about every 8 seconds until mock mode is turned off.
- The mock generator produces acceleration around 1 at rest (g units). Real accelerometer data is in m/s² and includes gravity (about 9.8 at rest), so `immobileAcc: 1.3` is never reached with real sensors; check this before relying on real detection.
- `HomePage` reads the config only in `aboutToAppear`; changes in Settings take effect after the home page is recreated.
- `SensorService.stop()` unsubscribes both sensors and clears the mock timer; keep that pairing.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch, or on the emulator with mock mode on. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- Add every new string to `base`, `en_US` and `tr_TR`.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
