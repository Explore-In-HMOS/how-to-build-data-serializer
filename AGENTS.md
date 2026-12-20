# How To Build Data Serializer

HarmonyOS smart watch codelab that runs a small health data serialization pipeline on local mock data. "Start Pipeline" on the home page opens a status page that steps through Reading, Parsing, Processing, Serializing, Saving and Completed: a mock XMI health record is read in 32-character chunks, parsed with the ArkTS XML pull parser, packed into an 11-byte binary packet with `buffer`, used for decimal-safe calorie metrics, serialized back to XMI and saved in Preferences. From the status page you can open the parsed health record, the generated XMI and the binary packet demo. No sensors, Health Kit, Wear Engine or network are involved. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavDestination` pages |
| SDK | Compatible HarmonyOS 5.0.0(12); no `targetSdkVersion` in `build-profile.json5` |
| Kits | ArkTS (`xml`, `buffer`), ArkData (`preferences`), Ability Kit, Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home page and `Navigation` host; runs the pipeline and writes status/result to `AppStorage` |
| `entry/src/main/ets/pages/PipelineStatusPage.ets` | Step status and links to the result pages |
| `entry/src/main/ets/pages/HealthRecordPage.ets` | Parsed record and decimal metrics |
| `entry/src/main/ets/pages/SerializedOutputPage.ets` | Generated XMI |
| `entry/src/main/ets/pages/BufferDemoPage.ets` | Encoded and decoded binary packet |
| `entry/src/main/ets/service/HealthDataPipeline.ets` | Orchestrator: stream, parse, buffer, decimal, serialize, save |
| `entry/src/main/ets/service/StreamProcessor.ets` | Chunked pass-through read |
| `entry/src/main/ets/service/XmlPullParserAdapter.ets`, `XmiSerializer.ets`, `ConvertmlAdapter.ets` | `xml.XmlPullParser` / `xml.XmlSerializer` wrappers and the record mapping |
| `entry/src/main/ets/service/FastBufferAdapter.ets` | Packet codec, big-endian: int16 heart rate, int32 steps, float32 calories, int8 SpO2 |
| `entry/src/main/ets/service/DecimalCalculator.ets` | Integer mantissa + scale decimal math |
| `entry/src/main/ets/service/LocalStorageService.ets` | Preferences store `serializer_store` (last record, XMI, status, run time) |
| `entry/src/main/ets/mock/` | `MOCK_INCOMING_XMI` record and `MOCK_PACKET` |
| `entry/src/main/ets/model/` | `HealthRecord`, `HealthMetricPacket` (`PACKET_SIZE = 11`), `PipelineStatus`, `KEY_STATUS`/`KEY_RESULT` |

## Data flow notes

- Pages share the `NavPathStack` through `@Provide('pathStack')` / `@Consume`, and read pipeline state from `AppStorage` keys `KEY_STATUS` and `KEY_RESULT`.
- `ConvertmlAdapter.parseXmiToObject` throws on a missing element or attribute; the pipeline turns any error into a `Failed` result with the message.
- Changing the packet layout means updating `PACKET_SIZE`, both codec methods and the layout comments together.
- `LocalStorageService.loadXmi` exists but nothing reads the saved data back.
- This repo has no test folders and no `entry/.gitignore`.

## Build and run

1. Open the repository root in DevEco Studio 5.0 or later (hvigor `modelVersion` 5.0.0).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep all data mock and local; label it as simulated in the UI.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2026 Explore-In-HMOS`.
