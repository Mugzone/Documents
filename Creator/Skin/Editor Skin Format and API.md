# Editor Skin Format and API

An installed editor skin is stored in the `editor` field of the skin configuration in `info.asm`. Its assets are stored under `editor/` in the skin package. `info.asm` is the serialized skin file, not a place to paste JSON. Use the editor configuration import and export actions to add or move this data. Existing gameplay images and `Meta.Script` are not automatically used by editor skins.

The in-app workflow is described in [Editor Skin Guide](Editor%20Skin%20Guide.md). This reference follows the `SkinFile.Types.EditorSkin` configuration used by Malody V 6.7.32. The complete [Editor Skin Demo MSP](../../Demo/EditorSkin/Editor%20Skin%20Demo.msp), standalone [configuration](../../Demo/EditorSkin/editor-config.json), and [Lua script](../../Demo/EditorSkin/editor/first-rail.elua) provide an importable example.

## Configuration structure

The standalone `editor-config.json` contains an `EditorSkin` object with top-level fields `layout`, `styles`, `modules`, and `script`. The skin package serializer nests this object under `editor` in `info.asm`. Resource paths are package-relative. Imported images, frame sequences, number images, and scripts belong under `editor/`, unless an existing root `.lua` file is deliberately used as the editor script. Keep the sibling `editor/` resource folder with the JSON when importing a configuration that references files.

### Styles and conditions

Each style has a `target` and may set an `image`, an `image.color`, `param.alpha`, and `scenes`. A style without conditions is a default. All conditions in one style must match. When several styles match, the last one in the configuration wins. Missing images fall back to the editor's original image. `alpha` ranges from 1 to 100.

Editor style conditions reuse `ModuleCondition`:

| Source | Value | Meaning |
| --- | ---: | --- |
| `NoteX` | 1 | Starting rail, numbered from 1 |
| `NoteType` | 7 | Note type |
| `Arrow` | 11 | Arrow direction |
| `BeatDenom` | 15 | Beat denominator |
| `NoteWidth` | 16 | Note width |
| `NoteLen` | 17 | Key note special width |
| Vivid note kind | 2000 | `MaChart.VividNoteKind` |

The editor workspace exposes these conditions according to the selected mode. The first rail is `1` in the `NoteX` condition and `0` in Lua's `note.x`.

### Targets

| Mode | Targets |
| --- | --- |
| Key | `key.note` and `key.hold` with `.head`, `.body`, and `.tail` for holds |
| Catch | `catch.note`, `catch.rain`, `catch.rain.background` |
| Ring | `ring.note`, `ring.hold` |
| Slide | `slide.note`, `slide.note.arrow`, `slide.wipe`, `slide.wipe.arrow`, and `slide.segment` with `.head`, `.body`, `.tail`, and `.node` |
| Live | `live.note` with `.head`, `.body`, `.tail`, `.node`, and `.arrow` for sliders |
| Cube | `cube.note`, `cube.note.arrow` |
| Pad | `pad.note` and `pad.hold` with `.head`, `.body`, and `.arrow` for holds |
| Taiko | `taiko.don`, `taiko.don.large`, `taiko.ka`, `taiko.ka.large`, `taiko.roll`, `taiko.roll.large`, `taiko.balloon` |

Append `.selected` to a target to provide a selected-state image, for example `key.note.selected`. Without one, the editor keeps its selection highlight. Field targets are `field.background`, `field.judge`, `field.column`, `field.column.limit` (Pro Key rail boundary), `field.beat`, and `field.divide`. The editor also accepts legacy editor-atlas image names as unconditional styles. Toolbar icons are not skin targets.

For field subdivision colors, `field.divide.2` means half beats including 2/4. `.4` means quarter or three-quarter beats. `.3` means other triplets. `.other` means other divisions, including fifths and sevenths. If no subgroup style exists, the generic `field.divide` style is used, then the default division color.

### Field layout

`layout` is optional. When present, values use a reference canvas whose height is 1080 units. `columnWidth` and `columnGap` apply to linear modes, with center-to-center distance equal to their sum. `fieldWidth` applies to Catch and Slide. Zero uses the scene width. `offsetX` and `offsetY` move the playfield. `judgeOffset` adjusts the timeline origin within it.

```json
{
  "layout": {
    "offsetX": 0,
    "offsetY": 0,
    "columnWidth": 114,
    "columnGap": 12,
    "fieldWidth": 0,
    "judgeOffset": 0,
    "noteInset": 20,
    "noteThickness": 1,
    "columnLineWidth": 3,
    "beatLineWidth": 4,
    "divideLineWidth": 2,
    "reverseScroll": false
  }
}
```

`noteInset` and `noteThickness` apply to Key. Widths or multipliers set to zero use their defaults, except `noteInset`, where zero means no horizontal inset when `layout` exists. `reverseScroll` reverses the time axis on the field without changing note-art orientation or chart data. Per-rail widths, arbitrary rail placement, and new Ring or 3D editing views are not supported.

## Modules

Declare visual modules in `modules`. Gameplay `modules` are not copied into the editor. Supported module types are image, solid color, frame, text, number, and fill image. Give script-accessible modules a name in `meta.desc`. Read script-value modules through `Module:GetString`, `GetNumber`, and `GetBool`.

`param.order` controls ordering within a layer. Modules can be placed behind the field, below notes, above notes, or in the top layer. Native editor controls remain above skin modules. Text `text.size` and number `number.height` use a percentage of the reference canvas height. Frame and number resources, including every sequence image, must be under `editor/`.

Image nine-slice margins are source-image pixels in left, top, right, bottom order. Image and frame modules can be flipped horizontally or vertically. Fill images can fill from either side. Anchors, offsets, width, and height can use percentages or canvas units (`U`), where the canvas height is 1080 U. Text modules can use the default font or the gameplay skin's Normal, Demi, or Bold font.

## Lua script

Set `script` to an `.elua` file under `editor/`. Gameplay `Meta.Script` does not run automatically in the editor. An editor script may point to an existing root `.lua` file, or an `.elua` file may explicitly load a gameplay script. Images still need editor declarations. `require("name")` first looks for a sibling module beside the current script, then `editor/name.elua` (and the legacy root `.lua` sibling when the entry is `.lua`).

The three Lua environments have different data and callbacks:

| Environment | Data and callbacks |
| --- | --- |
| Gameplay skin (`Meta.Script`) | Runs with the actual play session and supports gameplay callbacks such as `Update`, `OnHit`, and `OnInput`. Its runtime provides `Game`, `Module`, `Audio`, `Network`, and any mode-specific handlers. |
| Composer script preview | Uses preview values rather than a live chart. The preview `Chart` reports no notes and a fixed 160 BPM. It is useful for checking gameplay skin modules, not gameplay events or editor note callbacks. |
| Editor skin (`editor.script`) | Uses the current editable chart through `Game`, `Module`, and `Chart`. `OnEditorNote` controls note appearance, and `OnEditorSeek` can react to time jumps. The editor does not dispatch gameplay hit or input events. |

The editor also binds the shared `Play` and `Note` names, but they do not add gameplay hit or input behavior. The editor environment is separate from gameplay Lua and editor-plugin Lua. Its supported APIs are:

| Interface | Available members |
| --- | --- |
| `Game` | `Time()`, `AudioLength()`, `StartTime()`, `SystemTime()`, `BpmCount()`, `BpmAt(index)`, `Width()`, `Height()`, `TrackAngle()`, `SceneScale()`, `ChartInfo(key)`, `ReadChartCustom(key)`, `FieldMeta(key)`, `PlayMeta(key)`, `Language()`, `IsVersionGE(a,b,c)`, `Log(text)`, `ReadFile(path)`, `ReadBytes(path)` |
| `Module` | `Find(name)`, `Clone(module, name)`, `Shadow(module, lifetime)`, `GetString(key)`, `GetNumber(key)`, `GetBool(key)` |
| `Chart` | `ChartInfo(key)`, `ReadChartCustom(key)`, `NoteCount()`, `NoteAt(index)`, `BpmCount()`, `BpmAt(index)` |
| `Audio` | `Load(file)`, `LoadChart(file)`, `Play(id, volume)`, `Stop(id)` |

`BpmAt` and `NoteAt` use zero-based indexes. File reads are limited to skin-package resources. `WriteFile` and `WriteFileChart` do not write files in the editor. `HitEvent()` and `InputEvent()` return no event. Gameplay hit and input callbacks are not dispatched.

The script lifecycle supports `Init()`, `Update()`, `OnRetry()`, `OnVarChange()`, and optional `OnEditorSeek(time)`. Editor note visuals use `OnEditorNote(note, visual)`:

```lua
function OnEditorNote(note, visual)
    if note.x == 0 and note.beatDenom == 3 then
        visual:SetColor("main", 255, 112, 88)
    end
end
```

The callback data includes `nid`, `type`, `group`, `x`, `y`, `width`, `arrow`, `time`, `endtime`, `beatNumer`, `beatDenom`, `endBeatNumer`, `endBeatDenom`, `segments`, and `sample`. Beat fields come from the chart note. `note.x` uses zero-based lane coordinates, unlike the one-based `NoteX` style condition. `visual:SetSprite(part, file)` and `SetColor(part, r, g, b)` update editor appearance only. They do not change chart contents or editing hit areas. `main` is the basic visual part. Compound note targets expose the parts listed in the target table.

The callback is reapplied after note creation, property changes, undo/redo, and time seeks. Off-screen notes are updated when they enter the viewport. Long notes crossing the viewport are still updated. Use `Chart` to inspect the whole chart. Lua errors disable the editor skin script while leaving static styles and chart editing available.

### Dynamic module data and time triggers

Text modules can combine ordinary text with editor placeholders. Module `scenes` can also compare these values. The corresponding `source` numbers are shown below. `Tool` and `SelectedType` use their enum values.

| Placeholder | Value | `scenes.source` |
| --- | --- | ---: |
| `{editor.time}`, `{editor.timeMs}` | Current time in seconds or milliseconds | 1000, 1001 |
| `{editor.beat}`, `{editor.bar}` | Current beat and bar. Bars start at 1 and use the chart meter. | 1002, 1003 |
| `{editor.bpm}` | BPM at the current time | 1004 |
| `{editor.duration}`, `{editor.progress}` | Duration in seconds and progress from 0 to 100 | 1005, 1006 |
| `{editor.noteCount}` | Number of editable notes | 1007 |
| `{editor.playing}` | 1 while playing, otherwise 0 | 1008 |
| `{editor.tool}` | Current editor tool | 1009 |
| `{editor.selectedCount}` | Number of selected notes | 1010 |
| `{editor.selectedType}`, `{editor.selectedBeat}` | Type and beat of the earliest selected note. Empty when there is no selection. | 1011, 1012 |

Bindings refresh when time changes, playback starts or stops, the chart changes, or edits affect the values. `modules[].triggers` supports `SkinModuleTrigger.Time` (`source: 6`) with `flag: Occur` and `valint` in milliseconds. It shows the module at the specified chart time. Frame sequences calculate their frame from that trigger time when playback reaches it or seeks across it. Module parameter animations continue to use absolute chart time.
