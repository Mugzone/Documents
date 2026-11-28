# Skin Script API for Free Mode

[简体中文](皮肤脚本文档-自由模式.md)
[Basic skin script API](Skin%20Script%20API%20Basic.md)
> Assuming the reader already understands the skin script basics, free mode fully inherits the functionality of the basic mode

## Usage Cases
Since Malody V 6.0.0, the skin system supports Free Mode:
1. The script controls the appearance of each note.
2. The script controls the movement of each note.
3. The script controls each input event, judgments, and scoring.

## Data Structures
### NoteInfo
Note data, also called info, with the following structure:
```lua
local noteInfo = {
    nid = 0,  -- note id，unique
    group = 0,  -- note group
    type = 0,  -- See enums - Note type
    beatNumer = 0,
    beatDenom = 0,
    endBeatNumer = 0,
    endBeatDenom = 0,
    time = 160,  -- time for judgement
    endtime = 200,  -- end time for hold notes
    width = 40,
    arrow = 0,  -- See enums - Note arrow
    x = 1, -- Lane modes start at 1; Catch normally uses osu grid x + 1 (1-513)
    y = 1, -- Note position y，only valid for osu charts
    repeats = 0, -- only valid for osu charts, slider repeats
    extra = 0,
    extras = "",
    segments = {}, -- slide segments
    sample = "aaa.ogg" -- Note sample filename, added in 6.3.32
}
```

In Catch mode, `x` normally uses the osu grid coordinate plus 1. With Flip X enabled, it uses the flipped grid coordinate directly (0-512).

-- slide segments data
-- for slide: x and time are offset related to it's start point
-- for catch: x and y are the logic position of note
```lua
local segment = {
    x = 1,   -- 
    y = 1,
    time = 233  --time offset related to main time
}
```

### List
`Game:ReadBytes()` returns a .NET `List<byte>`, not a Lua array. Its length is read with `Count` and its first element uses index `0`:
```lua
function ReadBytesExample()
    local bytes = Game:ReadBytes("sample.bin")
    if bytes == nil then
        return 0
    end
    return bytes.Count, bytes[0]
end
```

## Script template
```lua
-- Called when initializing skins, returns true/false to indicate whether or not the current chart is supported for playing with skins
-- Optional, if filtering is not needed, do not declare the function
function CanPlay()
end

-- Called when a note is hit. Read the event through Game:HitEvent().
function OnHit()
end

-- Called for converted input events. Read the event through Game:InputEvent().
function OnInput()
end

-- After all the notes have been parsed, this function can be used to check all the notes and add virtual notes
-- Optional, if the processing is not needed, do not declare the function
function OnProcessNote()
end

-- Called before Note is about to appear
-- This function must exist
function OnDrawNote(info)
end

-- Called once per frame for all visible notes.
-- note: same as noteinfo in OnDrawNote
-- mod: module to bind to the note
-- percent: list, position value of each part of the note (head, tail, segments), 0 for appear, 1 for moment of judgement.
-- this function must exist
function OnNoteMove(info, mod, percent)
end

-- Handle raw keyboard input, with the same parameters as OnInput.
-- optional, if raw keyboard input is not needed, do not declare the function
function OnKey()
end

-- Called after a retry or seek resets the play timeline
function OnRetry()
end

-- If the script declares this function, the result will not be automatically showed when the play ends
-- optional，Available from 6.5.32
function OnFinish()
end

-- From 6.6.43, HTTP response callback. Called when request finishes (both success and failure).
-- Optional. If omitted, requests can still be sent but no response callback will be received.
function OnResponse(tag, content)
end
```

## API
Free Mode APIs require the Free Mode switch in Composer. Free Mode chart plays do not currently participate in global rankings.
Composer preview supports some of these APIs with preview values. `Chart:NoteCount()` returns 0 and `Chart:NoteAt()` returns an empty record. `Chart:BpmCount()` returns 1 and `Chart:BpmAt()` returns time 0 and BPM 160. `Play` setters do nothing, `Play:FindNoteByTime()` and `Play:FindNoteByTimeV2()` return nil, and the `Network` global is not available.
**All APIs start from 6.0.0 as default.**

### Chart API
> Example：notes = Chart:NoteCount()

|Function|Definition|Remarks|
|- |- |-|
|ChartInfo(string): string|Get chart metadata. Keys include version, creator, title, artist, bpm, level, key, note, od, ar, hp, cs, sm and tick. All values are strings. The osu! fields apply to osu! charts.|Keys are case-insensitive. Composer uses loaded chart data or preview values.|
|NoteCount(): int|Get the number of processed notes||
|NoteAt(int): info|Get note information at the specified index|Index is zero-based and follows note start order, from 0 to NoteCount-1. In Composer, NoteCount is 0 and NoteAt returns an empty record.|
|BpmCount(): int|Get the number of BPM records|Composer returns 1.|
|BpmAt(int): bpm|Get the BPM record at the specified index|Index is zero-based, from 0 to BpmCount-1. Composer returns time 0 and BPM 160.|
|ReadChartCustom(string): string|Read a custom value saved in the chart|Returns an empty string in Composer when no chart is loaded.|

### Note API
> Example: Note:GetGroup("demo")

|Function|Definition|Remarks|
|- |- |-|
|AddVirtual(info)|Add a virtual note. |Can only be called in OnProcessNote.See the Virtual Note section below|
|GetNoteModule(name, group): module|Get the note container for the current note. This is a non-standard module and does not support animation.<br>---<br>name: string, required note structure name<br>group: string, optional parent group name|Call from OnDrawNote. The container origin is at the center of the screen. See Note Container below.|
|GetGroup(name): module|Get the Note group container with the specified name. The container is a standard module that supports animation.|The group container is created automatically if it does not exist. The origin of the container is at the center of the screen.|

### Container API
> Can be used in both Note Container and Group Container.

|Function|Definition|Remarks|
|- |- |-|
|AddSprite(name, file, parent): module|Add image to the current note container, with parameters as follows:<br>---<br>name：string, unique name，**Required**<br>file：string, image file name，**Required**<br>parent：string, group container name，**Optional**|See the Note Container section below|
|AddGrid(name, file, parent): module|Add mesh grid to the current note container, with the same parameters as AddSprite.|See Grid Usage section below.|
|GetChild(name): module|Get child by name||
|Order: int|Set the drawing order of the note container||

### Grid API
|Function|Definition|Remarks|
|- |- |-|
|SetVertex(index, x, y)|Set a grid vertex. Index is zero-based from 0 to 3.|See Grid Usage section below.|

### Play API
> Example: Play:SetScore(114)

|Function|Definition|Remarks|
|- |- |-|
|IsAuto(): bool|Return true if Auto is Enabled||
|IsLuck(): bool|Return true if Luck is enabled||
|IsFlip(): bool|Return true if Flip is enabled||
|IsInvert(): bool|Return true if Invert is enabled||
|GetJudge(): int|The judgement level in use, See Enums - Judge Level||
|SetScore(int)|Set current total score||
|SetCombo(int)|Set current combo||
|SetFullCombo(bool)|Set whether full combo||
|SetAcc(float)|Set current accuracy, range [0,100]||
|SetHP(float)|Set current hp, range [0,100]||
|SetCountByType(judge, count)|Set the count for a built-in judge result.<br>judge: int, see Enums - Judge Result (Best=1, Cool=2, Good=3, Miss=4)<br>count: int|The result screen uses these four counts.|
|SetFinish()|Set the finish flag|See [Known issues](#known-issues).|
|SetNoteFinish(nid)|Set the note(by nid) has been judged||
|FindNoteByTime(lower, upper): info[]|Find unhit active notes whose time range overlaps the interval around the current judge time. Bounds are milliseconds relative to `Game:Time()`.|Returns nil if no notes match.|
|FindNoteByTimeV2(lower, upper): info[]|Find notes using the same interval as FindNoteByTime.|Returns nil if no notes match. The returned array may have a trailing nil sentinel.|
|SetMissTime(int)|Set the late window in milliseconds before an unhit note is automatically missed|0 disables automatic misses.|


### Network API
> Example: Network:DoRequest("demo", "https://example.com", "GET", "")

|Function|Definition|Remarks|
|- |- |- |
|**6.6.43** DoRequest(tag, url, method, data)|Send an async HTTP request with parameters:<br>---<br>tag: string, request tag, returned as-is in callback<br>url: string, absolute request URL<br>method: string, HTTP method, supports GET/POST (case-insensitive), empty means GET<br>data: string, request payload, supports JSON object string or query string (e.g. `a=1&b=2`)|Only available at runtime in free mode. No effect in Composer.|

Callback behavior:
- Use `OnResponse(tag, content)` to receive result (both success and failure).
- On success, `content` is the raw response body text from server.
- On failure, `content` is a JSON string: `{"code": <error_code>, "message": "..."}`.

### Hit Event API
> Extend basic hit event API

|Function|Definition|Remarks|
|- |- |-|
|NoteInfoEx(): info|Return full note info||

## Enums
### Judge Level
- Easy = 1
- Easy+ = 2
- Normal = 3
- Normal+ = 4
- Hard = 5
- Easy Pro = 11
- Easy+ Pro = 12
- Normal Pro = 13
- Normal+ Pro = 14
- Hard Pro = 15

## Concept
### Virtual Note
In the OnProcessNote function, a virtual Note (vnote) can be added by calling AddVirtual(info), which has exactly the same properties as a normal Note, and vnote can be used for the following purposes:
- Split a real note into multiple vnotes to achieve certain effects (such as splitting the rain type into several random notes in Catch mode).
- Add effect note
- Beat lines
Although the virtual note has the same properties as the normal note, the specific value meaning of each property is determined by the script itself. For example, note.width in the normal note indicates the width of the note, but the script can save custom value to width and handle the value in the OnDrawNote function.

### Note Container
Note container is not standard module, it contains images and meshes which represent a single note. 
Consider that there are usually hundreds of notes in chart, and each note needs a container to display, but it is a waste of memory to make container for each Note, especially when most of the notes have the same appearance. In order to improve performance, the engine actually reuses note containers with the same structure internally. For example, there are 2 types of notes as follows:
![Two note structures made from two and three child images](../../Resource/skin_notes.png)

The left note consists of 2 images, named structure A. The right note consists of 3 images, named structure B. How can the engine reuse containers properly while the structure of each note is known to the creator of the skin only? Therefore, the engine needs to know the type of each unique structure, in the following code:
```lua
function OnDrawNote(info)
    local root
    -- 根据Note类型设置容器
    if (info.type == 1) then
        root = Note:GetNoteModule("type-A")
    else
        root = Note:GetNoteModule("type-B")
    end
    root:AddSprite("bg", "purple.png")
    -- Add child modules for this structure
end
```

In this code, the script selects one of two note structures by note type. `GetNoteModule` returns a reusable container for that structure, or creates one if needed. When a note is hit or becomes invisible, its container returns to the reuse pool.

### Grid 
When drawing non-rectangular elements, you can use Grid. Grid can customize the relative positions of four vertices. As shown in the figure below:
![A note grid with four movable vertices](../../Resource/skin_grid.png)

The grid is made by the following code：
```lua
function OnDrawNote(info)
    local root = Note:GetNoteModule("normal")
    local body = root:AddGrid("body", "note.png")
    body:SetVertex(0, -100, -100)
    body:SetVertex(1, 100, -100)
    body:SetVertex(2, -120, 100)
    body:SetVertex(3, 150, 100)
end
```
Set all four vertex coordinates at least once. Invalid vertex positions can prevent the grid from displaying.

### Scoring
In Free Mode, the script can calculate score by itself and display it with modules. To show built-in result details, use `Play:SetCountByType()` with Best=1, Cool=2, Good=3 and Miss=4, and set the related score values. Unset result fields show 0.

## Demo
```lua
-- 只兼容4K Key谱
function CanPlay()
    key = tonumber(Chart:ChartInfo("key"))
    if (key == 4) then
        return true
    else
        return false
    end
end

function OnDrawNote(info)
    if (info.type == 1) then
        -- 普通note是一个单图
        local root = Note:GetNoteModule("normal")
        root:AddSprite("bg", "note-1.png")
    else
        -- Hold有头，尾，身体组成，头部有个小星星装饰
        local root = Note:GetNoteModule("hold")
        local body = root:AddSprite("bg", "note-2.png")
        local head = root:AddSprite("head", "note-2-head.png")
        local rear = root:AddSprite("rear", "note-2-rear.png")
        local star = root:AddSprite("star", "note-2-star.png", "head")
    end
end

function OnNoteMove(info, mod, p)
    -- note缩放从0开始，在打击时刻变成刚好1倍
    if (p[0] < 1) then
        mod.Scale = p[0]
    else
        mod.Scale = 1
    end
end
```

## Known issues

In the 6.7.32 runtime, `Play:SetFinish()` sets its internal finish flag, but the play-end flow does not read that flag. Calling it does not end play or open the result screen.
