# How to Properly Implement Scroll Components on HarmonyOS Wearables

HarmonyOS smart watch codelab on `Scroll` layout for round screens: a home menu and three demo pages that show why the `Scroll` gets the screen height while its child `Column` grows naturally, how one layout handles both short and overflowing content (add, remove and reset items, jump to top or bottom with a `Scroller`), and how safe padding plus bottom room keep content off the curved edges and the last button reachable. State lives in an MVVM view model. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page; demo pages are views switched by state, not routes |
| SDK | HarmonyOS 6.1.0(23), target and compatible (`build-profile.json5`); hvigor model 6.1.0 |
| Kits | ArkUI only for the sample logic (Ability Kit, Performance Analysis Kit, Core File Kit in the template abilities) |
| Permissions | None |
| Tested on | Huawei Watch 5, DevEco Studio wearable simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Only page: owns the `@State` view model and shows the view for `currentPage` |
| `entry/src/main/ets/viewmodel/ScrollGuideViewModel.ets` | `@Observed` view model: current page, overflow items, safe-area toggle, final action state |
| `entry/src/main/ets/model/ScrollModels.ets` | `DemoPage` enum, menu and item models, padding constants and item limits (min 2, default 7, max 12) |
| `entry/src/main/ets/views/HomeView.ets` | Menu of the three demos |
| `entry/src/main/ets/views/HeightAssignmentView.ets` | Correct vs wrong height assignment, rule badges and cards |
| `entry/src/main/ets/views/OverflowView.ets` | Dynamic list of items with add/remove/reset and top/bottom buttons |
| `entry/src/main/ets/views/RoundScreenView.ets` | Safe padding, optional safe-area circle overlay, final action button at the end |
| `entry/src/main/ets/components/GuideComponents.ets` | `PageHeader` (with back button), `InfoCard`, `RuleBadge` |
| `entry/src/main/resources/base/element/string.json` | All page texts |

## Scroll rules the sample teaches

- Give `Scroll` `.height('100%')`; never give its child `Column` a fixed or 100% height, or the scroll range breaks.
- Padding on the child `Column`: 26 left/right and 20 top for the round display, 40 bottom so the last control stays reachable (`ROUND_*` and `LONG_PAGE_BOTTOM_PADDING`).
- Views take the view model as `@ObjectLink`; replace `overflowItems` with a new array (as the view model does) so the `ForEach` updates.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep user-visible text in string resources, as the views do.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
