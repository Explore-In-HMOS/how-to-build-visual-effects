# How to Build Visual Effects

HarmonyOS smart watch codelab that shows eight ArkUI and ArkGraphics2D visual effects on one scrollable page. A preview surface (watch face with a complication card) changes with the selected chip: Foreground Blur (`foregroundBlurStyle`), Foreground Effect (`foregroundEffect` plus `saturate`/`brightness`), Motion Blur (`motionBlur` during a `PanGesture` swipe), Visual Effect (`visualEffect(uiEffect.createEffect())` with a `uiEffect` foreground filter), Image Effect (`effectKit` grayscale and sepia/contrast color matrices on a decoded `PixelMap`), Drawing Combination (`useEffect`, `backgroundEffect`, `renderGroup`), Color Gradient (multi-stop `linearGradient`) and Color Inversion (`allowForceDark`, `invert`). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.0(20), compatible 5.1.0(18) (`build-profile.json5`) |
| Kits | ArkUI, ArkGraphics 2D (`effectKit`, `uiEffect`), Image Kit (`image.createImageSource`, `PixelMap`), Ability Kit |
| Permissions | `ohos.permission.INTERNET` (declared; the code makes no network calls) |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | The whole demo: header, effect surface per `EffectDemoId`, chip row, status panel, image filter logic |
| `entry/src/main/ets/model/EffectDemo.ets` | `EffectDemoId` enum and `EFFECT_DEMOS` (chip label, title, hint) |
| `entry/src/main/ets/model/ImageMatrices.ets` | 4x5 `SEPIA_MATRIX` and `CONTRAST_MATRIX` for `effectKit.setColorMatrix` |
| `entry/src/main/resources/rawfile/effect_scene.jpg` | Photo decoded at start for the Image Effect demo |

## How the effects are wired

- Selecting a chip sets `selectedEffect` and resets the motion blur radius and swipe offset; each demo is a branch in the effect surface builder.
- Image Effect keeps the decoded original in `originalPixelMap` and always filters from it (`cloneSync` for "Original"), so filters do not stack. If `effect_scene.jpg` is missing, the status shows "Image unavailable".
- SDK 6.0.x `ForegroundEffectOptions` has only `radius`; color tuning is done with separate `saturate`/`brightness` attributes.

## Build and run

1. Open the repository root in DevEco Studio 6.0.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
