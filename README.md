# CozyGameData

Unofficial, community-maintained release design data archive for **Petit Planet** (`live_1.0`), structured for clean per-update Git diffs.

> [!NOTE]
> This is an **unofficial fan project** and is **not** affiliated with, endorsed by, sponsored by, or officially connected to HoYoverse, COGNOSPHERE PTE. LTD., or miHoYo. All game data, text, names, and trademarks remain the property of their respective owners.

## Layout

| Directory | Contents |
|---|---|
| `ExcelBinOutput/` | All non-empty ExcelData tables from `ed.obb` (724 tables, 79,801 rows) decoded with C# field names and types |
| `TextMap/` | Localized string tables across all 15 languages (`CHS`, `CHT`, `DE`, `EN`, `ES`, `FR`, `ID`, `IT`, `JP`, `KR`, `PT`, `RU`, `TH`, `TR`, `VI`), keyed by `TextMap` hash |
| `BinOutput/` | JSON/SRT/TXT configs from `MiHoYoBinData` (`Json/`, `AI/`, `ActionTimeline/`, `Ability/`, `Query/`, `FishCfg/`, `EntityBlueprint/`, `GamePlayEntity/`, `Blackboard/`, `ConfigVarTemplates/`, `Srt/`, etc.; excludes `PerformLipData/`) |
| `version.json` | Build, data/resource/silence revisions, and table/file counts for the current snapshot |

## Notes

- Text references in `ExcelBinOutput/` (`textid_*` and `*TextMapHash`) are `uint32` keys into `TextMap/TextMap<LANG>.json`.
- No game binaries, textures, audio, or personal data are included — structured text/JSON game configuration data only.

## Disclaimer & DMCA

This repository is provided strictly for non-commercial reference, research, and community wiki/tooling purposes. It is not an official distribution and contains no executable code, media assets, or proprietary binaries.

If you are a copyright holder or authorized representative and believe any content in this repository infringes your rights, please contact **`dmca [at] starcove [dot] wiki`** (replace `[at]` with `@` and `[dot]` with `.`) with details of the material in question, and it will be promptly reviewed and removed upon request.
