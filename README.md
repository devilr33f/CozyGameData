# CozyGameData

Release design data for **Petit Planet** (`live_1.0`), structured for clean per-update Git diffs.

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
