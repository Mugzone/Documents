# Skin capabilities

## Gameplay skins

Abilities supported by each skin API level.

| | L0 | L1 | L2 | L3 |
|-|-|-|-|-|
|Alias|Skin| Skin Pro | Skin Max | Skin Ultra|
|Add background modules| ✅ | ✅ | ✅ | ✅ |
|Frame animation |✅ | ✅ | ✅ | ✅ |
|Default event response | ✅ | ✅ | ✅ | ✅ |
|Replace note image| ✅ | ✅ | ✅ | ✅ |
|Add custom animation | ❌ | ✅ | ✅ | ✅ |
|Replace note appearance | ❌ | ❌ | ✅ | ✅ |
|Custom note movement |❌ | ❌ | ✅ | ✅ |
|Custom judgement | ❌ | ❌ | ❌ | ✅ |
|Custom scoring | ❌ | ❌ | ❌ | ✅ |

See [Basic API](Skin%20Script%20API%20Basic.md) and [Free Mode API](Skin%20Script%20API%20for%20Free%20Mode.md).

Import the [Skin Ultra demo](../../Demo/tuturial.msp) into your local skins and select it on a Slide chart. The demo draws its own notes, turns Slide segments into virtual Wipe notes, and sets the score and judgment counts. The script is `test.lua` inside the package.

### Mode settings and assets

| Mode | Settings and assets |
| --- | --- |
| Key | In Composer, use **Play Direction** and **Horizontal Position** in the skin information panel. Preview the skin to check the direction and placement of the playfield. |
| 4KSP | Use the `NoteSP`, `Timing NoteSP`, `Mine`, and `Mine NoteSP` modules. Match the starting lane with `NoteX` (from `1`) and the number of covered lanes with `NoteLen`. Unmatched notes use the legacy filenames below when present, then the recolored default note sprite. |
| Catch | Use `catch-hyperdash-ring` for the red-fruit ring and `catch-catcher-hyperdash` for the catcher during hyperdash. Without these assets, the game uses the built-in ring and colors the catcher. |

For a two-lane NoteSP across the middle of 4K, set `NoteX = 2` and `NoteLen = 2` on a `NoteSP` module.

| 4KSP note | Legacy asset names |
| --- | --- |
| NoteSP | `2l.png`, `2m.png`, `2r.png`, `3l.png`, `3r.png`, `4.png` |
| Timing NoteSP | `2sl.png`, `2sm.png`, `2sr.png`, `3sl.png`, `3sr.png`, `4s.png` |
| Mine and Mine NoteSP | `1b.png` through `4b.png`, by width |

Scroll speed follows the selected skin in Key, Taiko, Pad, Ring, Slide, Live, and Cube. The room's **SPEED Setting** and speed shortcuts change the global scroll speed for the current selection.

## Editor skins

Composer has a **Chart editor** view for Key (standard and Pro), Catch, Ring, Slide, and Cube. For Pad and Live, use editor configuration import and export from the local skin list. See the [Editor Skin Guide](Editor%20Skin%20Guide.md) and [Format and API](Editor%20Skin%20Format%20and%20API.md).

## 中文版 ##

### 游玩皮肤

不同皮肤 API 等级所支持的能力。

| | L0 | L1 | L2 | L3 |
|-|-|-|-|-|
|别名|Skin| Skin Pro | Skin Max | Skin Ultra|
|添加背景元素| ✅ | ✅ | ✅ | ✅ |
|帧动画 |✅ | ✅ | ✅ | ✅ |
|响应内置事件 | ✅ | ✅ | ✅ | ✅ |
|替换Note素材| ✅ | ✅ | ✅ | ✅ |
|自定义复杂动画 | ❌ | ✅ | ✅ | ✅ |
|自定义Note外观 | ❌ | ❌ | ✅ | ✅ |
|自定义Note路径 |❌ | ❌ | ✅ | ✅ |
|自定义判定 | ❌ | ❌ | ❌ | ✅ |
|自定义计分 | ❌ | ❌ | ❌ | ✅ |

参见[基础脚本](皮肤脚本文档-基础.md)和[自由模式脚本](皮肤脚本文档-自由模式.md)。

将 [Skin Ultra 示例包](../../Demo/tuturial.msp)导入本地皮肤，在 Slide 谱面选用。示例会自行绘制音符，将 Slide 片段转为虚拟 Wipe 音符，并设置分数与判定计数。脚本位于包内的 `test.lua`。

#### 模式设置与素材

| 模式 | 设置与素材 |
| --- | --- |
| Key | 在 Composer 的皮肤信息面板设置「游玩方向」和「水平位置」，通过预览检查音符方向和游玩区位置。 |
| 4KSP | 使用 `NoteSP`、`Timing NoteSP`、`Mine` 和 `Mine NoteSP` 元件。`NoteX` 匹配起始轨道（从 `1` 开始），`NoteLen` 匹配覆盖轨数。未匹配到对应元件时，优先使用下表中的旧版文件，缺少文件时使用带颜色的默认音符。 |
| Catch | 使用 `catch-hyperdash-ring` 替换红果外圈，使用 `catch-catcher-hyperdash` 替换加速时的接盘。缺少素材时使用内置外圈及接盘着色。 |

例如，4K 中间两轨的 NoteSP 可使用 `NoteSP` 元件，条件设为 `NoteX = 2`、`NoteLen = 2`。

| 4KSP 音符 | 旧版素材名 |
| --- | --- |
| NoteSP | `2l.png`、`2m.png`、`2r.png`、`3l.png`、`3r.png`、`4.png` |
| Timing NoteSP | `2sl.png`、`2sm.png`、`2sr.png`、`3sl.png`、`3sr.png`、`4s.png` |
| Mine 和 Mine NoteSP | `1b.png` 到 `4b.png`，按覆盖轨数选用 |

Key、Taiko、Pad、Ring、Slide、Live 和 Cube 的流速跟随所选皮肤。房间中的 **SPEED Setting** 与流速快捷键修改当前选择的全局流速。

### 编辑器皮肤

Key（普通与 Pro）、Catch、Ring、Slide 和 Cube 可在 Composer 切换到「编辑界面」。Pad 和 Live 可在本地皮肤列表中导入或导出编辑器皮肤配置。参见[编辑器皮肤制作指南](编辑器皮肤制作指南.md)与[格式和脚本参考](编辑器皮肤格式与脚本.md)。
