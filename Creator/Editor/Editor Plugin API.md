
# EditorPlugin

## Plugin Type

0. Trigger plugin: Run once from the plugin menu or its assigned shortcut
1. Review plugin: Run when AI Review is started
2. Interaction plugin: Enable or disable through the Editor plugin toolbar. While enabled, click, drag, and key events are forwarded to the plugin

## Plugin entry

Import a `.lua` script or `.zip` package from the Editor plugin panel. A plugin is available in the mode set by `PluginMode`.

`PluginRequire` must contain a three-part client version such as `6.7.32`. The script must define `PluginName`, `PluginMode`, `PluginType`, and the entry function required by its type. `Init()` is optional and runs when the script loads. The Editor loads a plugin only for the mode selected by `PluginMode`. Supported mode values are listed under [Mode](#mode).

## Data description

### Note

The Note object is returned in the form of NoteID, and the ID is an int value, which is globally unique, but does not guarantee continuity. Other properties of Note can be queried through ID. Note or id mentioned below refer to NoteID.

### Beat

The Editor uses lots of beat values, such as 2:1/4, which means that the second beat with offset by 1/4 beat. The script uses the following structure to represent this value:

```lua
{
    beat = 2,
    numor = 1,
    denom = 4
}
```

This structure is called **beat**


### BPM
```lua
{
    beat = {beat=2, numor=0, denom=4},
    bpm = 160,
    delay = 0
}
```

This structure is called**bpm**

### Effect
```lua
{
    beat = {beat=2, numor=0, denom=4},
    type = "hs",
    value = 4
}
```

This structure is called**effect**

## Script template

```lua
PluginIcon = 'icon.png'  -- Optional icon for Type-2 interaction plugins, place beside the Lua file (supported since 5.0.2)
PluginName = 'Name' -- Used for display
PluginMode = 0 -- For which mode, see [Enums - Mode]
PluginType = 0 -- 0: trigger, 1: review, 2: interaction
PluginRequire = '5.0.1' -- Minimum client version, in major.minor.patch form

-- Type-0 and Type-1 plugins use Run
function Run()
end

-- Type-2 interaction plugins define OnClick, the full drag trio, or both
function OnClick()
end
function OnDragStart()
end
function OnDragMove()
end
function OnDragEnd()
end

-- Optional initialization callback
function Init()
end

-- Optional Type-2 callbacks, supported since 6.0.42
function OnKey(key, down)
end
function OnActive()
end
function OnDeactive()
end

-- Optional tool group for a Type-2 plugin, available in 6.7.12.
-- Return nil when there are no more tools.
function GetToolGroup(order)
    if order ~= 0 then return nil end
    return {index=0, icon='tool.png', name='Tool'}
end
-- Available in 6.7.12
function OnChangeTool(index)
end

-- Optional HTTP response callback, supported since 6.6.43
-- Called for both successful and failed requests
function OnResponse(tag, content)
end
```

For Type-2 plugins, `OnClick()` or all three drag callbacks must be defined. `GetClickX()`, `GetClickBeat()`, and `GetClickBeatFree()` read the current click or drag event position. `OnKey(key, down)` receives a Unity key code as an integer. The `down` argument is true on press and false on release. `OnActive()` and `OnDeactive()` run when the interaction plugin is selected or deselected.

`GetToolGroup(order)` and `OnChangeTool(index)` are optional and available in 6.7.12. The Editor requests orders from 0 through 9 and stops at the first `nil`. Return a table with `index` and `icon` fields, for example `{index=0, icon='tool.png', name='Tool'}`. The icon is loaded relative to the plugin file. `OnChangeTool(index)` receives the selected tool's `index` or `-1` when the selection is cleared.

## API doc

Version labels identify a client release in which the API is available, where known.

### Query API

> Using **Editor:** to Access

| Lua function name | Definition | Remarks |
| --- | --- | --- |
| GetSelectNotes():array | Get the selected note IDs | Returns an array with a `.Length` property. Returns nil when no notes are selected |
| GetNoteCount():int | Current total number of Notes |  |
| GetCurrentTime():number | Get the millisecond value of audio time |  |
| GetCurrentBeat():beat | Gets the beat value of audio time |  |
| GetCurrentDivide():int | Get the current beat divide | Returns the denominator, 1/4 returns 4 |
| GetNoteAt(index):id | Get the note ID at an index | `index` starts at 0. Returns -1 when out of range |
| GetNoteTime(id,head):number | Get Note head/tail time in milliseconds | Pass true for the head or false for the tail. Returns -1 when the Note or tail is unavailable |
| GetNoteBeat(id,head):beat | Get Note head/tail beat value | Pass true for the head or false for the tail. Returns all -1 when the Note or tail is unavailable |
| GetNoteX(id):int | Get Note's horizontal unit coordinates, tracks, etc., starting from 0 | Returns -1 if note is not found |
| GetNoteType(id):int | Get Note type code | Returns -1 if the note is missing. See [Known issues](#known-issues) for Hold and Rain values |
| GetNoteFlag(id):int | Get the arrow direction and arrow type of Note, see [NoteFlag](#noteflag) | Returns -1 if note is not found |
| GetNoteWidth(id):int | Get Note width | Returns -1 if note is not found |
| GetNoteSlideBodyCount(id):int | Get the number of body segments of a Slide or Live slide | Returns -1 if the Note is missing or not a segmented type. Returns 0 when the segment list is empty |
| GetNoteSlideBodyBeat(id,index):beat | Get a segment's beat offset from the head | For Slide or Live slide segments, valid indices are 0 through count - 1. Returns all -1 when the Note is missing, has no segments, or `index` is at least count. See [Known issues](#known-issues) for negative indices |
| GetNoteSlideBodyX(id,index):int | Get a segment's X offset from the head | For Slide or Live slide segments, valid indices are 0 through count - 1. Returns -1 when the Note is missing, has no segments, or `index` is at least count. See [Known issues](#known-issues) for negative indices |
| **6.0.72** GetNoteGroup(id):int | Get the group number of a Note | Returns -1 if the Note is not found |
| GetClickX():int | Get the horizontal unit coordinate at the current click or drag position | Type-2 interaction plugin API. For track-based modes, the left side returns -1 and the right side returns track count + 1, such as 5 in 4K |
| GetClickBeat():beat | Get the beat at the current click or drag position | Type-2 interaction plugin API. Aligned to the current divide. See [Known issues](#known-issues) for Pad mode |
| **6.0.0** GetClickBeatFree():beat | Get the beat at the current click or drag position, aligned to 1/32 | Type-2 interaction plugin API. See [Known issues](#known-issues) for Pad mode |
| **6.0.0** ChartInfo(key):string | Get chart metadata by key | Lookup is case-insensitive. Keys include `version`, `creator`, `title`, `artist`, `bpm`, `level`, `key` (track count), `note`, `hp`, `cs`, `ar`, `od`, `sm`, `tick`, `cid`, and `sid` |
| **6.5.12** GetSystemTime():int | Get system Unix time | |

### Review API

> Use **Review:** to Access

| Lua function name | Definition | Remarks |
| --- | --- | --- |
| Review:SetResult(bool,string) | Set the review result to pass or fail | Pass the failure reason when the first argument is false |

### Operating API

> Using **Editor:** to Access

These editing APIs support undo by default. Use `StartBatch()` and `FinishBatch()` to apply several edits as one undo action.

| Lua function name | Definition | Remarks |
| --- | --- | --- |
| StartBatch() | Start a group of actions |  |
| FinishBatch() | Apply and close the current group | Call once after the grouped operations |
| DeleteNote(id) | Delete the specified note |  |
| AddNote(type):id | Create a Note of the specified type | See [NoteType](#notetype) for the supported type and mode combinations |
| SetNoteBeat(id,beat,head) | Set the Note head or tail beat | Pass true for the head or false for the tail. The time is a beat value |
| SetNoteX(id,int) | Set the horizontal unit coordinates of note |  |
| SetNoteFlag(id,int) | Set arrow direction, arrow type |  |
| SetNoteWidth(id,int) | Set note width |  |
| AddNoteSlideBody(id,beat) | Append a segment to the end of a Slide or Live slide |  |
| SetNoteSlideBodyX(id,index,int) | Set a segment's X offset from the head | For a Slide or Live slide, with `index` starting at 0 |
| DeleteNoteSlideBody(id) | Clear all segments of a Slide or Live slide |  |
| DeleteNoteSlideBody(id,index) | Delete the segment at `index` and all following segments | For a Slide or Live slide, with `index` starting at 0 |
| **6.0.0** SetNoteGroup(id,int) | Set the group number of note |  |
| **6.0.72** SelectNote(id)  | Select note | Interaction plugin API |

### Timing API

> Using **Editor:** to Access

| Lua function name            | Definition             | Remarks                    |
|-----------------------------|------------------------------------|------------------------------|
| **6.0.62** AddTime(beat, bpm, delay) | Add or replace the BPM point at `beat` | `bpm` and `delay` are numbers |
| **6.0.62** DeleteTime(beat) | Remove BPM at giving beat | |
| **6.0.62** AddEffect(beat, type, value) | Add or replace an effect point<br>- `type`: `sv`, `hs`, or `jump` | |
| **6.0.62** DeleteEffect(beat, type) | Remove Effect at giving beat and type | |
| **6.0.72** GetTimeCount():int | Current total number of BPMs | |
| **6.0.72** GetEffectCount():int | Current total number of Effects | | 
| **6.0.72** GetTimeAt(index):bpm | Get the BPM point by index | `index` starts at 0. Returns nil when out of range |
| **6.0.72** GetEffectAt(index):effect | Get the effect point by index | `index` starts at 0. Returns nil when out of range |

### Graphic API

> Using **Editor:** to Access

| Lua function name                  | Definition                          | Remarks                          |
|------------------------------|----------------------------------|------------------------------|
| **6.0.0** AddSprite(name,file):mod | Add a Sprite to the editing area and return its Editor-specific Module | `name` is the module name and `file` is relative to the plugin file |
| **6.0.0** AddText(name,content):mod | Add text to the editing area and return its Editor-specific Module |  |
| **6.0.0** RemoveModule(name) | Remove a module by name |  |
| **6.0.42** AddSpriteUndo(name,file) | Add a Sprite with undo support | Same arguments as `AddSprite` |
| **6.0.42** AddTextUndo(name,content) | Add text with undo support | Same arguments as `AddText` |
| **6.0.42** RemoveSpriteUndo(name) | Remove a Sprite with undo support |  |
| **6.0.42** FindModule(name):mod | Find a module by name |  |


### Auxiliary API

> Using **Editor:** to Access

| Lua function name | Definition | Remarks |
| --- | --- | --- |
| ShowMessage(string) | Show a short message |  |
| **5.2.6** MakeBeat(int,int,int): beat | Create a beat struct |  |
| BeatAdd(beat,beat):beat | Add two beat |  |
| BeatMinus(beat,beat):beat | Subtraction of two beat |  |
| SeekTo(beat) | Seek to the specified beat |  |
| SeekTo(number) | Seek to the specified milliseconds |  |
| **5.4.32** CallShortcut(int) | Call internal function, see enums below |  |
| **5.4.72** GetUserInput(default, function) | Get input text from user | default: string, default text<br>function: function(string) callback |
| **6.0.52** GetUserInput(title, default, function) | Get input text from user |  |
| GetUserSelect(title,callback) | Show a confirmation dialog | `callback(bool)` receives true for OK and false for cancel |
| GetUserOption(title,opt1,opt2,opt3,opt4,callback) | Show a dialog with up to four choices | `callback(int)` receives 1–4 for the selected option, or -1 on cancel. Options `opt2`–`opt4` may be empty |
| **6.0.0** ReadFile(name):string | Read a text file from plugin config or the chart folder | Plugin config is checked first |
| **6.0.0** WriteFile(name,string) | Write a text file to the chart folder |  |
| WriteFilePlugin(name,string) | Write a text file to plugin config |  |
| **6.0.22** ReadData(key, psw):string | Read cross-plugin shared data, use the same psw value if share data within a group of plugins | |
| **6.0.22** WriteData(key, psw, data) | Write value to cross-plugin shared data | |
| **6.0.42** `ReadBytes(name):List<byte>` | Read binary content from files in chart folder | Returns a .NET byte list with `Count` and zero-based indexing |
| ReadFileSelect(prompt,callback) | Prompt the user to select a text file and pass its content to `callback(string)` | Callback runs after a file is selected and read |
| ReadBytesSelect(prompt,callback) | Prompt the user to select a file and pass its bytes to `callback(List<byte>)` | Callback runs after a file is selected and read |
| **6.4.2** ShowTip(string)   | Show following text with cursor | |
| SetGridLine(line) | Set the horizontal grid line count | Type-2 interaction plugin API. Values are clamped to 1–100. See [Known issues](#known-issues) for Pad mode |
| **6.6.22** ReadChartCustom(name): string | Read custom key-value from chart | |
| **6.6.22** WriteChartCustom(key,value) | Write a custom key-value to chart | Returns nothing |
| **6.6.43** DoRequest(tag, url, method, data) | Send async HTTP request | - tag: string, request tag, returned as-is in callback<br>- url: string, absolute request URL<br>- method: string, supports GET/POST (case-insensitive), empty means GET<br>- data: string, supports JSON object string or query string (e.g. `a=1&b=2`) |



HTTP callback behavior:
- Use `OnResponse(tag, content)` to receive request result (both success and failure).
- On success, `content` is the raw response body text from server.
- On failure, `content` is a JSON string: `{"code": <error_code>, "message": "..."}`.

## Known issues

- `GetNoteType(id)` returns Hold as 8 and Rain as 0. `AddNote(type)` uses Hold=128 and Rain=8.
- `AddNote(type)` has no creation path for Step, DJ, Taiko, or Live Flick notes. Use the type and mode combinations listed under [NoteType](#notetype).
- `GetClickBeat()` and `GetClickBeatFree()` raise an error in Pad mode because the Pad grid does not implement beat conversion. `SetGridLine(line)` has no effect in Pad mode.
- `GetNoteSlideBodyBeat(id,index)` and `GetNoteSlideBodyX(id,index)` do not check negative indices. Use indices from 0 through the segment count minus 1.

## Enums

### NoteType

The following legacy type codes are accepted by `AddNote(type)` for each listed mode.

* Key/Catch/Pad/Slide/Live/Cube mode Normal type = 1
* Catchmode Rain type = 8
* Key/Pad/Ring/CubeMode Hold Type = 128
* Wipe type for Slide/Live/Cube mode = 1024
* Slide type for Slide/Live mode = 2048
* Live mode Flick type code = 16384

### Mode

* Key = 0
* Step = 1
* DJ = 2
* Step = 1
* DJ = 2
* Catch = 3
* Pad = 4
* Taiko = 5
* Ring = 6
* Slide = 7
* Live = 8
* Cube = 9

### NoteFlag

* No direction = 0
* Flick tag = 1
* Right = 2
* Up = 4
* Left = 8
* Down = 16
* Own direction = 32

### Internal Functions

* Speed up playrate = 7
* Slow down playrate = 8
* Increase grid scale = 39
* Decrease grid scale = 40

## Others

### Editor-Specific Module
Editor-Specific Module is inhertied from Module without animation support, see [Skin-Module](../Skin/Skin%20Script%20API%20Basic.md), The differences are below:

| Param         | Definition                            | Remarks      |
| ---------------- | --------------------------------------- | ------------ |
| X                | Percent value of X                      |              |
| Y                | Invalid                 |              |
| Beat             | Beat value of Y
| Width            | Percent value of Width                       |              |
| Height           | Unit value of Height                        |              |
| HeightBeat       | Beat value of Height

## Demo

### Trigger plugin

```lua
-- Delete selected notes
function Run()
    local notes = Editor:GetSelectNotes()
    if notes == nil then return end
    Editor:StartBatch()
    for i=0,notes.Length-1 do
        Editor:DeleteNote(notes[i])
    end
    Editor:FinishBatch()
end
```

```lua
-- Move selected note one beat later
function Run()
    local notes = Editor:GetSelectNotes()
    if notes == nil or notes.Length == 0 then return end
    local nid = notes[0]
    local beat = Editor:GetNoteBeat(nid, true)
    beat.beat = beat.beat + 1
    Editor:StartBatch()
    Editor:SetNoteBeat(nid, beat, true)
    Editor:FinishBatch()
end
```

```lua
-- Add a slide with 3 segments
function Run()
    Editor:StartBatch()
    local nid = Editor:AddNote(2048)
    Editor:SetNoteX(nid, 0)
    Editor:SetNoteWidth(nid, 1)
    local beat = {beat=2, numor=0, denom=4}
    Editor:SetNoteBeat(nid, beat, true)
    beat.numor = 1
    Editor:AddNoteSlideBody(nid, beat)
    Editor:SetNoteSlideBodyX(nid, 0, -1)
    beat.numor = 2
    Editor:AddNoteSlideBody(nid, beat)
    Editor:SetNoteSlideBodyX(nid, 1, 1)
    beat.numor = 3
    Editor:AddNoteSlideBody(nid, beat)
    Editor:SetNoteSlideBodyX(nid, 2, -1)
    Editor:FinishBatch()
end
```

### Review plugin

```lua
PluginName = "Overmap"
PluginMode = 0
PluginType = 1
PluginRequire = '5.0.1'

function Run()
    local count = Editor:GetNoteCount()
    if count > 100 then
        Review:SetResult(false, "Overmap!")
    end
    -- Return nothing if no error
end
```

### Interaction plugin

```lua
-- Add a note at click point
PluginName = 'Add Note'
PluginMode = 0 -- Key mode
PluginType = 2
PluginRequire = '5.0.1'

function OnClick()
    local x = Editor:GetClickX()
    local tracks = tonumber(Editor:ChartInfo("key"))
    if x < 0 or x >= tracks then return end
    local beat = Editor:GetClickBeat()
    Editor:StartBatch()
    local nid = Editor:AddNote(1)
    Editor:SetNoteX(nid, x)
    Editor:SetNoteBeat(nid, beat, true)
    Editor:FinishBatch()
end
```

```lua
PluginName = 'Add Pattern'
PluginMode = 0
PluginType = 2
PluginRequire = '5.0.1'

function OnClick()
    local x = Editor:GetClickX()
    local tracks = tonumber(Editor:ChartInfo("key"))
    if x < 0 or x >= tracks then return end
    local beat = Editor:GetClickBeat()
    local div = Editor:GetCurrentDivide()
    Editor:StartBatch()
    local nid = Editor:AddNote(1)
    Editor:SetNoteX(nid, x)
    Editor:SetNoteBeat(nid, beat, true)
    for i=x+1,tracks-1 do
        nid = Editor:AddNote(1)
        Editor:SetNoteX(nid, i)
        local delta = {beat =0, numor = 1, denom=div}
        beat = Editor:BeatAdd(beat, delta)
        Editor:SetNoteBeat(nid, beat, true)
    end
    Editor:FinishBatch()
end
```
