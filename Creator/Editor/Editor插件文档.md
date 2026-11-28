# Editor插件设计
> 📍 最后修订：2026-11-27


## 插件分类

1. 触发类插件（`PluginType = 0`）：通过快捷键或菜单选择触发⼀次
2. 审核类插件（`PluginType = 1`）：运⾏AI Review时触发⼀次
3. 交互增强类插件（`PluginType = 2`）：通过Editor插件⾯板开启或关闭，开启状态下，Editor的点击、拖拽和按键事件会转发给插件

## 插件⼊⼝

插件脚本从Editor插件⾯板导⼊，可导⼊`.lua`⽂件或`.zip`包。`PluginMode`指定插件适⽤的游玩模式。Editor只加载与当前谱⾯模式相同的插件。模式值参⻅[Mode](#mode)。

触发类插件收纳在更多功能菜单中。审核类插件在执⾏AI Review时⾃动调⽤。交互增强类插件可在Editor插件⾯板中启⽤，也可⾃定义图标（5.0.2起⽀持）。

## 数据说明

### Note

其中Note对象以NoteID的形式返回，ID是int型，全局唯⼀，但不保证连续。通过ID可以查询Note的其他属性。

下⽂提到的Note或者id，均指NoteID。

### 节拍

Editor会⽤到⼤量的节拍值，⽐如2:1/4,意思是第⼆拍基础上偏移1/4拍。脚本使⽤如下的结构代表这个值：

```lua
{
    beat = 2,
    numor = 1,
    denom = 4
}
```

下⽂将这个结构称为**beat**

### BPM
```lua
{
    beat = {beat=2, numor=0, denom=4},
    bpm = 160,
    delay = 0
}
```

下⽂将这个结构称为**bpm**

### 效果点
```lua
{
    beat = {beat=2, numor=0, denom=4},
    type = "hs",
    value = 4
}
```

下⽂将这个结构称为**effect**

## 脚本模板

```lua
PluginIcon = 'icon.png'  -- 交互增强类插件的可选图标，放在Lua脚本同⽬录下；5.0.2起⽀持
PluginName = '插件名称' -- ⽤于显⽰的插件名称
PluginMode = 0 -- 适⽤的游玩模式，参⻅【各类枚举值-Mode】
PluginType = 0 -- 插件类型：0触发，1审核，2交互增强
PluginRequire = '5.0.1' -- 插件需要的客⼾端最低版本，格式为主版本.次版本.修订版本

-- 触发类和审核类插件需要实现Run
function Run()

end

-- 交互增强类插件至少实现OnClick，或完整实现三个拖拽回调；也可两者都实现
function OnClick()

end

function OnDragStart()
end
function OnDragMove()
end
function OnDragEnd()
end

-- 6.0.42起支持
function OnKey(key, down)
end

-- 6.0.42起支持，插件被启动时触发
function OnActive()
end

-- 6.0.42起支持，激活状态的插件被禁用时触发
function OnDeactive()
end

-- 6.7.12版本已支持：按顺序返回交互工具；没有更多工具时返回nil
function GetToolGroup(order)
    if order ~= 0 then return nil end
    return {index=0, icon='tool.png', name='工具'}
end

-- 6.7.12版本已支持：切换工具时触发；取消选择时index为-1
function OnChangeTool(index)
end

-- 可选，脚本加载时调用
function Init()
end

-- 6.6.43起支持，网络请求结果回调。请求完成（成功或失败）后触发
-- 可选，如果不声明该函数，将不会收到网络回包
function OnResponse(tag, content)
end
```

`GetToolGroup(order)`和`OnChangeTool(index)`在6.7.12版本已支持。Editor按0到9的顺序请求工具，并在首次收到`nil`时停止。返回值可包含`index`、`icon`和`name`。图标路径相对于插件脚本⽂件。`OnChangeTool(index)`接收当前工具的`index`。取消选择时收到`-1`。`OnKey(key, down)`中的`key`是Unity按键码整数，按下时`down`为`true`，松开时为`false`。`OnActive()`和`OnDeactive()`分别在交互插件启用和停用时调用。

## 接⼝⽂档

以下接⼝没有特别指定的，都是从客⼾端5.0.1版本开始⽀持

### 查询接⼝

> 使⽤**Editor:**访问

| lua函数名                     | 定义                                       | 备注                              |
|------------------------------|-------------------------------------------|----------------------------------|
| GetSelectNotes():array       | 获取当前选中的NoteID数组                        | 使用`.Length`获取数组长度。没有选中Note时返回nil |
| GetNoteCount():int           | 当前Note总数                                 |                                  |
| GetCurrentTime():number      | 获取当前时刻的毫秒值                               |                                  |
| GetCurrentBeat():beat        | 获取当前时刻的节拍值                               |                                  |
| GetCurrentDivide():int       | 获取当前的节拍分度                                | 返回分⺟值，1/4返回4                    |
| GetNoteAt(index):id          | 获取按序号在第index位的NoteID                       | `index`从0开始。超出范围时返回-1      |
| GetNoteTime(id,head):number  | 获取Note头部/尾部时间毫秒值                          | `head`为true取头部，false取尾部。Note不存在或没有尾部时返回-1 |
| GetNoteBeat(id,head):beat    | 获取Note头部/尾部时间节拍值                          | `head`为true取头部，false取尾部。Note不存在或没有尾部时返回全-1 |
| GetNoteX(id):int             | 获取Note的横向单位坐标，轨道等，从0开始                    | 找不到note时返回-1                    |
| GetNoteType(id):int          | 获取Note类型                                 | 找不到Note时返回-1。Hold和Rain返回值参⻅[已知问题](#已知问题) |
| GetNoteFlag(id):int          | 获取Note的箭头⽅向，箭头类型，参⻅【各<br>类枚举值-NoteFlag】   | 找不到note时返回-1                    |
| GetNoteWidth(id):int         | 获取Note宽度                                 | 找不到note时返回-1                    |
| GetNoteSlideBodyCount(id):int | 获取Slide或Live Slide的身体片段数 | Note不存在或不是分段Note时返回-1。身体片段数为0时返回0 |
| GetNoteSlideBodyBeat(id,index):beat | 获取身体片段相对头部的节拍偏移值 | 对Slide或Live Slide，有效序号从0到片段数减1。Note不存在、没有身体片段或序号不小于片段数时返回全-1。负序号行为参⻅[已知问题](#已知问题) |
| GetNoteSlideBodyX(id,index):int | 获取身体片段相对头部的X偏移值 | 对Slide或Live Slide，有效序号从0到片段数减1。Note不存在、没有身体片段或序号不小于片段数时返回-1。负序号行为参⻅[已知问题](#已知问题) |
| **6.0.72** GetNoteGroup(id):int | 获取Note的分组编号   | |
| GetClickX():int              | 获得当前点击或拖拽位置的横向单位坐标                    | 仅供交互增强类插件使用。轨道模式下点到左侧返回-1，右侧返回轨道数+1，如4K返回5 |
| GetClickBeat():beat          | 获得当前点击或拖拽位置的节拍值，对齐到当前分度             | 仅供交互增强类插件使用。Pad模式的行为参⻅[已知问题](#已知问题) |
| **6.0.0** GetClickBeatFree():beat | 获得当前点击或拖拽位置的节拍值，对齐到1/32分度          | 仅供交互增强类插件使用。Pad模式的行为参⻅[已知问题](#已知问题) |
| **6.0.0** ChartInfo(key):string | 获取谱面信息                                  | 参数不区分大小写。键包括`version`、`creator`、`title`、`artist`、`bpm`、`level`、`key`（轨道数）、`note`、`hp`、`cs`、`ar`、`od`、`sm`、`tick`、`cid`和`sid` |
| **6.5.12** GetSystemTime():int | 获得系统Unix时间值  | |
### 审核接⼝

> 使⽤**Review:**访问

| lua函数名               | 定义                  | 备注             |
|----------------------|---------------------|----------------|
| Review:SetResult(bool,string) | 设置审核结果为通过或失败 | 第一个参数为false时传入失败原因 |

### 操作接⼝

> 使⽤**Editor:**访问

以下编辑接口默认支持撤销。使用`StartBatch()`和`FinishBatch()`可以将多个操作合并为一次撤销。每次开始组合后都应调用`FinishBatch()`结束。

| lua函数名                      | 定义                               | 备注                          |
|-----------------------------|------------------------------------|------------------------------|
| StartBatch()                | 开始⼀个操作组合，整个组合可以⼀起撤销               |                              |
| FinishBatch()               | 关闭⽬前打开的操作组合，并⽴刻执⾏                  | 每个组合调用一次              |
| DeleteNote(id)              | 删除指定note                          |                              |
| AddNote(type):id            | 创建指定类型的空Note                         | 仅支持下方列出的类型与模式组合，参⻅【各类枚举值-Note类型】 |
| SetNoteBeat(id,beat,head)   | 设置Note的头部或尾部节拍值                    | `head`为true设置头部、false设置尾部。不⽀持设置毫秒值 |
| SetNoteX(id,int)            | 设置note的横向单位坐标                      |                              |
| SetNoteFlag(id,int)         | 设置箭头⽅向，箭头类型                        |                              |
| SetNoteWidth(id,int)        | 设置note宽度                           |                              |
| AddNoteSlideBody(id,beat)   | 向Slide或Live Slide身体尾部追加片段，beat为相对头部的节拍值 |                              |
| SetNoteSlideBodyX(id,index,x) | 设置身体片段相对头部的X偏移                    | 用于Slide或Live Slide。`index`从0开始 |
| DeleteNoteSlideBody(id)     | 清空Slide或Live Slide的身体数据                |                              |
| DeleteNoteSlideBody(id,index) | 删除从指定片段开始及其后的所有身体片段          | 用于Slide或Live Slide。`index`从0开始 |
| **6.0.0** SetNoteGroup(id,int)   | 设置Note的分组编号                        |                              |
| **6.0.72** SelectNote(id)  | 选中Note | 仅供交互增强类插件使用 |

### 时间点接口

> 使⽤**Editor:**访问

| lua函数名                      | 定义                               | 备注                          |
|-----------------------------|------------------------------------|------------------------------|
| **6.0.62** AddTime(beat, bpm, delay) | 添加或替换指定节拍处的BPM时间点 | `bpm`和`delay`为数值 |
| **6.0.62** DeleteTime(beat) | 删除指定位置的时间点 | |
| **6.0.62** AddEffect(beat, type, value) | 添加或替换效果点<br>- `type`为`sv`、`hs`或`jump` | |
| **6.0.62** DeleteEffect(beat, type) | 删除指定位置和类型的效果点 | |
| **6.0.72** GetTimeCount():int | 获取当前BPM时间点数量 | |
| **6.0.72** GetEffectCount():int | 获取当前效果点数量 | | 
| **6.0.72** GetTimeAt(index):bpm | 获取按序号在第index位的BPM信息 | `index`从0开始。超出范围时返回nil |
| **6.0.72** GetEffectAt(index):effect | 获取按序号在第index位的效果点信息 | `index`从0开始。超出范围时返回nil |

### 图形接⼝

> 使⽤**Editor:**访问

| lua函数名                       | 定义                              | 备注                           |
|------------------------------|----------------------------------|------------------------------|
| **6.0.0** AddSprite(name,file):mod | 向编辑区添加⾃定义图像，返回Editor定制Module对象。参见后文定制Module一节说明。| `name`为对象名。`file`为相对于插件脚本文件的图像路径 |
| **6.0.0** AddText(name,content):mod | 向编辑区添加⾃定义⽂本，<br>返回Editor定制Module<br>对象。参见后文定制Module一节说明。 |                              |
| **6.0.0** RemoveModule(name)      | 删除⼀个⾃定义对象                       |                              |
| **6.0.42** AddSpriteUndo(name,file) | 添加图像并支持撤销 | 参数同`AddSprite` |
| **6.0.42** AddTextUndo(name,content) | 功能同AddText，但支持撤销 | |
| **6.0.42** RemoveSpriteUndo(name)      | 删除图像并支持撤销 | |
| **6.0.42** FindModule(name):mod | 根据name查找对象 | | 

### 辅助接⼝
> 使⽤**Editor:**访问

| lua函数名                       | 定义                            | 备注                          |
|------------------------------|-------------------------------|------------------------------|
| ShowMessage(string)          | 显⽰⼀条短消息                       |                              |
| **5.2.6** MakeBeat(int,int,int):beat | 创建⼀个beat结构                    |                              |
| BeatAdd(beat,beat):beat      | 两个beat结构相加                    |                              |
| BeatMinus(beat,beat):beat    | 两个beat结构相减                    |                              |
| SeekTo(beat)                 | 滚动到指定节拍                       |                              |
| SeekTo(number)               | 滚动到指定毫秒                       |                              |
| **5.4.32** CallShortcut(int)      | 调⽤内置功能，对应关系⻅枚举定义              |                              |
| **5.4.72** GetUserInput(default, function) | 获取⼀个⽤⼾输⼊                      | default:string,默认⽂字<br>function:function(string)类型回调 |
| **6.0.52** GetUserInput(title, default, function) | 获取⼀个⽤⼾输⼊ |  |
| GetUserSelect(title,callback) | 显示确认对话框 | `callback(bool)`。确认时为true，取消时为false |
| GetUserOption(title,opt1,opt2,opt3,opt4,callback) | 显示最多包含4个选项的对话框 | `callback(int)`。选择时返回1到4，取消时返回-1。`opt2`到`opt4`可为空字符串 |
| **6.0.0** ReadFile(name):string   | 读取文本文件                            | 先读取插件配置目录。未找到时再读取谱面目录 |
| **6.0.0** WriteFile(name,string)  | 写入文本到谱面目录下的指定文件              |                              |
| WriteFilePlugin(name,string) | 写入文本到插件配置目录                      |                              |
| **6.0.22** ReadData(key, psw):string | 读取插件间共享数据。同一组插件使用相同`psw`值 | |
| **6.0.22** WriteData(key, psw, data) | 写入插件间共享数据 | |
| **6.0.42** `ReadBytes(name):List<byte>` | 读取谱面目录下指定文件的二进制内容 | 返回.NET字节列表，可通过`Count`和从0开始的序号访问 |
| ReadFileSelect(prompt,callback) | 提示用户选择文本文件，并将文件内容传给回调 | 选择并读取文件后调用`callback(string)` |
| ReadBytesSelect(prompt,callback) | 提示用户选择文件，并将文件字节传给回调 | 选择并读取文件后调用`callback(List<byte>)` |
| **6.4.2** ShowTip(string)   | 在鼠标旁边显示跟随的文本内容 | |
| SetGridLine(line) | 设置横向网格线数 | 交互增强类插件使用。数值限制在1到100，Pad模式下无效 |
| **6.6.22** ReadChartCustom(name): string | 获取谱面的自定义数据 | |
| **6.6.22** WriteChartCustom(key,value) | 向谱面写入自定义键值数据 | 无返回值 |
| **6.6.43** DoRequest(tag, url, method, data) | 发起异步HTTP请求 | - tag: string, 请求标记，会在回调原样返回<br>- url: string, 完整请求地址<br>- method: string, 支持GET/POST（不区分大小写），为空时按GET处理<br>- data: string, 支持 JSON Object 字符串或 query string（如 `a=1&b=2`） |


网络回调说明：
- 通过 `OnResponse(tag, content)` 接收请求结果（无论成功或失败）。
- 成功时，`content` 为服务端返回的原始文本。
- 失败时，`content` 为JSON字符串：`{"code": <错误码>, "message": "..."}`。

## 已知问题

- `GetNoteType(id)`返回Hold=8、Rain=0。`AddNote(type)`创建类型使用Hold=128、Rain=8。
- `AddNote(type)`不支持Step、DJ、Taiko模式或Live Flick。仅使用下方枚举列出的类型与模式组合。
- Pad模式下调用`GetClickBeat()`或`GetClickBeatFree()`会报错，因为Pad网格尚未实现节拍转换。`SetGridLine(line)`在Pad模式下无效果。
- `GetNoteSlideBodyBeat(id,index)`和`GetNoteSlideBodyX(id,index)`不检查负序号。序号应使用0到片段数减1。

## 各类枚举值

### Note类型

以下为`AddNote(type)`使用的类型码与支持的模式组合。

- Key/Catch/Pad/Slide/Live/Cube模式普通类型=1
- Catch模式Rain类型=8
- Key/Pad/Ring/Cube模式的Hold类型=128
- Slide/Live/Cube模式的Wipe类型=1024
- Slide/Live模式的Slide类型=2048
- Live模式的Flick类型码=16384

### Mode

- Key=0
- Step=1
- DJ=2
- Catch=3
- Pad=4
- Taiko=5
- Ring=6
- Slide=7
- Live=8
- Cube=9

### NoteFlag

- ⽆⽅向=0
- Flick标记=1
- 向右=2
- 向上=4
- 向左=8
- 向下=16
- ⾃有⽅向=32

### 内置功能序号

- 增加播放速度=7
- 降低播放速度=8
- 增加缩放=39
- 降低缩放=40

## 其他说明

### 定制Module对象
定制对象继承通用Module的基础属性，参见[皮肤文档-Module](../Skin/皮肤脚本文档-基础.md)，但不支持动画。与通用Module的区别如下：

| 属性名           | 定义                                    | 备注         |
| ---------------- | --------------------------------------- | ------------ |
| X                | X 坐标的百分比值                       |              |
| Y                | 无效                          |              |
| Beat             | Y方向的Beat值
| Width            | 宽度的百分比值                        |              |
| Height           | 高度的单位值                            |              |
| HeightBeat       | 高度的Beat值

## 主要API调⽤演⽰

### 触发类插件

```lua
-- 删除选中的Note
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
-- 将选中的Note往后移一拍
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
-- 创建一条由3个片段组成的Slide；仅用于Slide模式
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

### 审核类插件

```lua
PluginName = 'Overmap'
PluginMode = 0
PluginType = 1
PluginRequire = '5.0.1'

function Run()
    if Editor:GetNoteCount() > 100 then
        Review:SetResult(false, 'Overmap!')
    end
    -- 没有错误时无需设置结果
end
```

### 交互增强类插件

```lua
PluginName = '点击放置Note'
PluginMode = 0 -- Key模式
PluginType = 2
PluginRequire = '5.0.1'

function OnClick()
    local x = Editor:GetClickX()
    local tracks = tonumber(Editor:ChartInfo('key'))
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
PluginMode = 0 -- Key模式
PluginType = 2
PluginRequire = '5.0.1'

function OnClick()
    local x = Editor:GetClickX()
    local tracks = tonumber(Editor:ChartInfo('key'))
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
        local delta = {beat=0, numor=1, denom=div}
        beat = Editor:BeatAdd(beat, delta)
        Editor:SetNoteBeat(nid, beat, true)
    end
    Editor:FinishBatch()
end
```
