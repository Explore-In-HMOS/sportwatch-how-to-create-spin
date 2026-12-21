# sportwatch-howto-create-spin

SportWatch codelab for rotating an image with CSS keyframes. One page shows a centered image; each tap plays the next 90 degree rotation, and a swipe to the right closes the app. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | HarmonyOS 4.0.0(10), compatible; no target set (`build-profile.json5`) |
| System modules | `@system.app` (`app.terminate`) |
| Permissions | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/js/MainAbility/pages/index/index.js` | `rotateImage` picks the next animation, `swipe` exits |
| `entry/src/main/js/MainAbility/pages/index/index.css` | Keyframes `rotate0` to `rotate3` and the 250 ms duration |
| `entry/src/main/js/MainAbility/pages/index/index.hml` | Image with `animation-name` bound to `animationName` |
| `entry/src/main/js/MainAbility/common/huawei.png` | The rotated image |
| `entry/src/main/config.json` | App and module config: bundle name, device type, page list |

## How the rotation works

- There is one keyframe set per quarter turn: `rotate0` is 0 to 90 degrees, `rotate3` is 270 to 360. `index` cycles through 0 to 3.
- An animation restarts only when `animationName` changes, which is why there are four sets instead of one.
- `animation-fill-mode: forwards` keeps the image at the end angle between taps.
- `animationName` starts as `rotate0`, so that rotation plays on load and the first tap sets the same name again.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on the SportWatch emulator or a physical watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).

## Conventions

- Lite JS only: no `@kit.*` imports and no ArkUI components. The only import is `@system.app`.
- Keep the end angle of each keyframe set equal to the start angle of the next one.
- README and project titles use title case for every word: "How To ...", not "How to ...".
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
