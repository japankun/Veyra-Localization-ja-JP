# Veyra-Localization-ja-JP

以下の RadioSub 版から 字幕データを Gemini-3.8-flash、DeepSeek-V4-Pro-Qwen3.5-9B で日本語化したやつ。
Gemini のみだと処理できない単語があるのでハイブリットです。

- https://github.com/Likely7/Veyra-NRVideo/releases/tag/v2.2.6
- Veyra-LocalizationPlus とは互換性がないかも？

```
Veyra/
└── GameSub/
    ├── languages/
    │   └ ja/
    │      ├── npc.sqlite <-add
    │      ├── pack.json <-add
    │      ├── police_unified.sqlite <-add
    │      └── radio.sqlite <-add
    ├── engine.json
    ├── ...
    ├── prepare-needed.txt
    ├── prepare-ready.txt
    ├── update-sources.json
    └── resources.json <-edit
```

# Edit `resources.json` as follows

```json
{
  "version": 1,
  "resources": [
    {
      "id": "radio",
      "enabled": true,
      "revision": "2026-12-07-snapmatic-mix-v1",
      "backend": "compact",
      "priority": 10,
      "database": "radio/tracks.sqlite",
      "subtitles": {
        "default": "languages/ja/radio.sqlite"
      },
      "config": "radio/engine.json",
      "index": "radio/postings.index.json"
    },
    {
      "id": "npc",
      "enabled": true,
      "revision": "2026-12-05-street-dogwalker-v5-packed-v1",
      "backend": "compact",
      "priority": 20,
      "database": "npc/fingerprints.sqlite",
      "subtitles": {
        "default": "languages/ja/npc.sqlite"
      },
      "config": "npc/engine.json",
      "conversations": "npc/conversations.json",
      "index": "npc/npc.postings.index.json"
    },
    {
      "id": "music",
      "revision": "2026-12-05-csv-polish-v2-zh-Hans-zh-Hant",
      "enabled": true,
      "backend": "compact",
      "database": "music/tracks.sqlite",
      "subtitles": {
        "zh-Hans": "music/subtitles.zh-Hans.sqlite",
        "zh-Hant": "music/subtitles.zh-Hant.sqlite",
        "default": "music/subtitles.zh-Hans.sqlite"
      },
      "config": "music/engine.json",
      "priority": 15,
      "index": "music/postings.index.json"
    },
    {
      "id": "police_unified",
      "backend": "police_unified",
      "database": "police/unified.tracks.sqlite",
      "index": "police/unified.postings.index.json",
      "track_index": "police/unified.track-postings.index.json",
      "templates": "police/unified.dct.templates.json",
      "spectral_templates": "police/unified.spectral.templates.json",
      "subtitles": {
        "default": "languages/ja/police_unified.sqlite"
      },
      "config": "police/unified.engine.json",
      "police_metadata": "police/police-metadata.sqlite",
      "revision": "ee1740748603203501742270f54bf848a3fbe18891996f82ebd0c83d55356d97",
      "priority": 30,
      "enabled": true
    }
  ]
}
```

# Veyra Setting

### Setting > Game Subtitle Enhancement > Subtitle language
- [x] Enable Game Subtitle Enhancement
- Chinese first

# その他

元になった多言語字幕プロジェクトがあるみたい。後で知りました。
- https://github.com/liusihang/GTAVI-LocalizationPlus-Translations/releases

# License

|Repository|License|
|---|---|
|https://github.com/Likely7/Veyra-NRVideo|GPL-3.0 license|
|https://github.com/liusihang/GTAVI-LocalizationPlus-Translations|GPL-3.0 license, Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)|

Community translations may vary in accuracy and fluency. Automated checks verify file structure and compatibility, not linguistic quality.

Project-owned code and tools are released under GPL-3.0. Community members' original translation contributions are shared under CC BY-SA 4.0 to the extent they hold the rights. Third-party game dialogue, lyrics, and other source materials are not covered by these grants.
https://github.com/liusihang/GTAVI-LocalizationPlus-Translations
