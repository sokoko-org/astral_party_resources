# 星引擎 Party 美术资源

本仓库保存静态美术、动态表情、名片动画、地图、卡牌、筹码图标、可播放音频及角色面板

## 查表

| 文件 | 键 | 值 |
| --- | --- | --- |
| `char_names.json` | 角色 / 怪物 id | 名称 |
| `char_art/manifest.json` | 角色 / 怪物 id | `{name, files}`，files 为该角色目录下的文件 |
| `map_names.json` | 地图 id | 名称 |
| `map_art/manifest.json` | 地图 id | `{name, files}` |
| `card_art/cards.json` | 卡牌 id | `{name, image}`，image 相对 `card_art/`，无图为 null；共用卡图的卡各占一行 |
| `card_art/manifest.json` | 分类（handcard / cardback / cardback_item） | 文件列表 |
| `relic_art/relics.json` | 筹码 id | `{name, image}`，image 相对 `relic_art/`（即 `<id>.png`），无图为 null |

怪物的局内半身像和卡面在各自目录下，命名同英雄：`bust_<id>_0.png`、`card_<id>.png`。

美术资源版权属于《吉星派对》开发团队。本仓库不对这些资源授予使用或再分发许可；“仅作资源展示与本地开发使用”是仓库用途说明，不代表版权方授权。使用、修改或再分发这些资源前，请先取得版权方许可。
