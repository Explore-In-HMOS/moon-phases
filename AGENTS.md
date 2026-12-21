# MoonPhases

HarmonyOS smart watch app that computes the moon phase offline. A two-page `Swiper` shows today's moon (Lottie animation that plays up to the current phase, phase name, illumination, age, distance, countdowns to the next full and new moon) and a 14-cell calendar of phase icons. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one `@Entry` page with a `Swiper` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI, Ability Kit, Performance Analysis Kit |
| OHPM packages | `@ohos/lottie` ^2.0.25 (root `oh-package.json5`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.moon_phases` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Swiper` with the two pages; computes `moonData` once at start |
| `entry/src/main/ets/pages/MoonPage.ets` | Today's phase, details and countdowns |
| `entry/src/main/ets/pages/CalendarPage.ets` | "NEXT 14 DAYS" grid, 4 cells per row |
| `entry/src/main/ets/utils/MoonCalculator.ets` | All calculations; pure functions without UI dependencies |
| `entry/src/main/ets/components/MoonPhaseLottie.ets` | Canvas and Lottie playback |
| `entry/src/main/ets/components/MoonPhaseIcon.ets` | Maps phase icon 1 to 8 to a rawfile PNG |
| `entry/src/main/ets/components/TextComponents.ets` | Shared text styles |
| `entry/src/main/resources/rawfile/` | `moon-phases.json` (Lottie) and phase images `0.png` to `105.png` in steps of 15 |

## How the calculation works

- Age is the time since the new moon of 2000-01-06 18:14 UTC modulo the mean synodic month (29.530588670 days). `phase` is 0 to 1: 0 new, 0.5 full.
- Illumination is a cosine of the phase; distance is a cosine between 356,500 and 406,700 km over the anomalistic month. Both are approximations.
- Phase names and icons come from the boundary table in `getPhaseInfo`.
- The animation plays frames 0 to `phase * 120` (clamped to 1 to 119) and slows down over the last 30%. `lottie.destroy` runs in `aboutToDisappear`.
- `generateCalendarDays` never advances `rollingDate`, so all 14 cells currently show today's date and phase.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (the README names 5.1.0.820); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
