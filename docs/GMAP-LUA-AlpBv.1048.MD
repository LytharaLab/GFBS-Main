# GMAP-LUA 地图脚本教程

适用版本 **GFBS : Main 2AlpBv.1048 (更高版本可能部分适用)** · Minecraft 1.20.1 Forge

GMAP-LUA 是世界存档里的脚本工程，也是按 `F9` 打开的游戏内 IDE。GF-LUA 是在里面写的语言，语法从 Luau 衍生。做一张设施地图时，可以让服务端脚本管门、灯和流程，让客户端脚本管各玩家看到的临时效果，再把两边都要用的配置放到模块里。

> 如需更深层了解 GF-LUA (AlpBv1048)，请查看 [GF-LUA相关源码](./gfluacode/GFLUAVM-SRC-AlpBv1048.zip) <!-- 内部仓库中不使用 -->
---

- [1048 更新了什么](#1048-更新了什么) · Class Hook、Lamp 查询和 GFBS 原生接口
- [1047 更新了什么](#1047-更新了什么) · 调用栈内存和 IDE 运行侧提示
- [1046 更新了什么](#1046-更新了什么) · 全局心跳、帧回调和自适应预算
- [入门](#入门) · 安装、建文件、运行第一段脚本
- [基础](#基础) · 从变量、循环和表写到函数与类型标注
- [进阶](#进阶) · 模块、脚本互调、虚拟文件、事件和调试
- [用 Class Hook 监听游戏事件](#用-class-hook-监听游戏事件) · 查看可用类、监听电网与客户端区块
- [心跳与帧回调](#心跳与帧回调) · 选择时钟、订阅和解除回调
- [原生 API](#原生-api) · Minecraft、红石、NBT、FDNN 与 CC:Tweaked
- [灯具与电网](#灯具与电网) · 读单灯、查电网、控制闪烁
- [GFBS 系列模组](#gfbs-系列模组) · 音频、界面与 3D 模型
- [排错](#排错) · 脚本没跑、按键没反应、为什么原生调用报错

## 1048 更新了什么

| 功能 | 这版可以做什么 |
| --- | --- |
| Class Hook | 按游戏事件的完整 Java 类名订阅。在当前入口用 `IO.ClassHook.list()` 查看可用类和字段，运行中可以登记和解除监听。 |
| Lamp | 两侧可用 `IO.World.Lamp.get` 查单灯、用 `getGrid` 读电网。服务端读目标状态，客户端可看实际显示状态与发光强度。 |
| 设备与表现 | 补充 Alarm 预设、Gate 类型、3D-CONSOLE 场景、设施广播、倒计时、镜头、音乐、调色、曝光、GSE、LEN、GFBS-RP 和 DMR 的查询或控制。各接口的运行侧和返回值见后面的表。 |

现有地图的普通事件、脚本互调和旧 API 名称可以继续使用。写灯具脚本时，可以在入口初始化时先读电网，再监听后续操作。

## 1047 更新了什么

| 功能 | 这版可以做什么 |
| --- | --- |
| 调用栈 | 函数返回、异常退栈和任务取消时立即退还栈帧的内存额度。挂起的协程继续计入预算。 |
| IDE | 识别 `IO.CCT.Comp` 等原生命名空间。客户端脚本调用服务端 API 时提示运行侧错误。共享模块能查看两侧 API 的补全和签名，实际可用的接口由加载它的入口决定。 |

## 1046 更新了什么

| 功能 | 这版可以做什么 |
| --- | --- |
| 全局心跳 | `RunService.Heartbeat` 以 60 Hz 为目标。服务端在游戏 tick 之间有空闲时推进 Lua，负载升高时自动缩减执行时间。 |
| 游戏 Tick 与 GTick | `RunService.Tick` 跟随 Minecraft 游戏 tick。`RunService.GTick` 在服务端接收 GFBS-Ticker 的 tick 编号及积压信息。 |
| 客户端帧回调 | `RunService.PreRender` 和 `RunService.RenderStepped` 提供绘制前的回调，带帧间秒差和插值进度。 |
| 协程和预算 | `task.wait(n)` 继续按游戏 tick 等待。`task.waitSeconds(seconds)` 按秒等待。调度器按实际指令消耗为可运行脚本分配剩余额度。 |

原有脚本可以继续使用 `World`、`Events`、`FDNN`、`CCIO` 等旧名称。新例子统一写成 `IO` 形式。协程和标准库继续用 `task`、`math`、`table` 等原有名字。

1045 加入的消息排队和 CC:Tweaked 外设对象继续适用。已有按游戏 tick 编写的红石、方块和流程脚本可以直接使用。按现实时间计时的循环可改用 `task.waitSeconds`。随画面更新的表现可接入客户端帧回调。

维护接口时，可在 `LuaApi.java` 按 GMAP-LUA 核心、Minecraft、GFBS-Main、系列与外部模组四组查定义。IDE 使用这些定义提供分层补全、签名提示和运行侧过滤。

## 入门

### 进游戏之前

用 **Java 17** 启动 Minecraft **1.20.1**。下面这组版本与 1048 的构建配置一致。把模组 JAR 放进对应 Forge 实例的 `mods` 文件夹。联机时，客户端和服务端都装这组必需模组。

| 组件 | 版本 |
| --- | --- |
| Forge | `47.4.21` |
| GFBS : Main | `gfbs_main-2.0-alpbv.1048.jar` |
| GFBS-Auralis | `2.3.2` |
| GFBS-Morphe | `1.0.1` |
| GFBS-glTF | `1.6.2` |
| CC:Tweaked | `1.120.2`，Minecraft 1.20.1 Forge 版 |

先建一张允许作弊的单人练习世界。联机编辑需要 **OP3** 或更高权限，由服主在服务端授予。在世界里按 **`F9`**，也可以在聊天栏输入 `/GFBsMain gmaplua edit`。专用服控制台可以查状态，但打开编辑器需要有一个游戏内玩家。

### 跑起来再说

1. 点「新文件夹」，输入 `tutorial`，确认。
2. 选中 `tutorial`，点「新脚本」。在「虚拟路径」里填 `tutorial/hello.lua`。选中文件夹时会自动带出 `tutorial/`，接着输文件名就行。「脚本类型」选「服务端脚本」，点确认。
3. 点开左侧的 `hello.lua`，在编辑区贴入下面这行。

```lua
print("你好，GMAP-LUA！")
```

4. 按 `Ctrl+S`。底部会显示新的工程修订。此时文件仍是「已禁用」。
5. 右击左侧的脚本或它的标签页，选 **「启用并实行」**。打开底部「输出」，应该能看到服务端消息 `你好，GMAP-LUA！`。
6. 改一下问候语，再按 `Ctrl+S`。这回保存成功后，已启用的脚本会用新源码重跑一次。想用当前发布版再试一遍，就右击选「重启脚本」。

`print` 会写日志。本次连接打开过 IDE 后，即使收起编辑器，服务端消息也会继续送到客户端。重新打开 IDE 可以在「输出」里查看，也可以去服务端 `logs/latest.log` 查。单人世界看当前游戏实例的日志。这个脚本只有一句，入口执行完就会等着。右击「禁用并停止」以后，进出世界也不会再执行它。

再在同一个文件夹建 `tutorial/hello-client.lua`，类型选「客户端脚本」。贴入代码，右击「启用并实行」。这次到输出面板切换「客户端」筛选。

```lua
print("我在", IO.World.dimension(), "当前日时间", IO.World.getTime())
```

在主世界，维度会显示 `minecraft:overworld`。同一条服务端入口在服务器上运行一份，客户端入口在装有相应运行时的玩家电脑上各运行一份。后加入的玩家也会加载已启用的客户端脚本。切换客户端关卡时，脚本会在新关卡重新初始化。

### 认一下窗口

上方的「资源」按钮打开地图的虚拟文件面板，可切换模板、服务端实例和各玩家的客户端实例。左边是脚本「资源管理器」。点目录名前的箭头折叠，点脚本切换标签。上方可以建文件、移动、删除、刷新、保存和重启。同一个脚本的草稿、滚动位置和撤销记录留在自己的标签页。底部 `▤` 按钮可以展开输出等面板，空间小就拖一拖面板的上缘。

| 想做什么 | 怎么操作 |
| --- | --- |
| 找脚本、跳到某一行 | `Ctrl+P` 按路径搜索。`Ctrl+L` 输入行号。 |
| 切换或关闭标签 | `Ctrl+Tab` 向后切换，`Ctrl+Shift+Tab` 向前。`Ctrl+W` 关当前标签。 |
| 查找、替换 | `Ctrl+F` 查找，`Ctrl+H` 展开替换。`Aa` 切换大小写匹配。 |
| 看函数参数或变量类型 | 鼠标停在符号上，或在调用中看当前参数提示。函数前连着写的 `---` 文档注释也会出现在提示里。 |
| 找一个函数能用的名字 | `Ctrl+Space` 补全，方向键选条目，`Tab` 或 `Enter` 接受。补全会考虑当前脚本的运行侧。 |
| 找定义 | `F12` 或 `Ctrl` + 单击。有源码位置时可跳到本文件或关联模块。 |
| 整理几行代码 | 选中后用 `Tab` 缩进、`Shift+Tab` 退一层、`Ctrl+/` 开关行注释。 |
| 撤回一次编辑 | `Ctrl+Z` 撤销，`Ctrl+Y` 或 `Ctrl+Shift+Z` 重做。 |
| 检查语法和结构 | 「问题」看诊断，「大纲」找函数与类型别名。点条目可跳到对应位置。 |
| 只看我关心的输出 | 「输出」支持文本过滤和运行侧筛选。点有源码位置的消息可跳转，点堆栈里的帧可定位异常。 |

写到一半要回游戏时按 `F9` 收起 IDE，本次连接的本地草稿会保留。用「关闭」或 `Esc` 退出时，如果还有未同步或未发布的私有草稿，IDE 可能会询问是否丢弃。

### 文件类型和运行状态

| 新建时选的类型 | 执行方式 | 能 `require` 的模块 |
| --- | --- | --- |
| 服务端脚本 | 启用后由服务器运行入口 | 服务端模块、共享模块 |
| 客户端脚本 | 启用后由每位玩家的客户端运行入口 | 客户端模块、共享模块 |
| 服务端模块 | 由服务端入口或模块按需加载 | 服务端模块、共享模块 |
| 客户端模块 | 由客户端入口或模块按需加载 | 客户端模块、共享模块 |
| 共享模块 | 由引用它的一侧按需加载，各自有状态 | 共享模块 |

「保存」与 `Ctrl+S` 会把当前文件交给服务器验证并发布，保留启用状态。验证失败时草稿会留在原处，可点报错位置回去修改。「启用并实行」验证并发布入口的当前草稿，随后启动它。模块对应的菜单叫「启用模块」，启用后可供 `require` 加载。「禁用并停止」会退出正在运行的实例，保留已发布文件。正在被启用入口引用的模块不能直接禁用，IDE 会给出依赖位置。

重启会拿已发布源码从入口重来，局部状态、监听器、任务和脚本管理的临时资源会重新建立。新发布的入口，以及引用了变动模块的入口，会在后续 tick 重新运行。脚本已经放下的方块和显式存档的设置仍保留。

虚拟路径用 `/` 分隔，比如 `tutorial/hello.lua`。先建好父文件夹，再建脚本。段名可用字母、数字、点、连字符和下划线。`hello.lua` 的 `.lua` 是文件名的一部分。移动或改名后，检查引用它的 `require`，保存时会校验已启用文件的依赖。删除文件夹会一并删除其中的文件。

| 命令 | 用途 |
| --- | --- |
| `/GFBsMain gmaplua edit` | 游戏内打开 IDE，需要 OP3。 |
| `/GFBsMain gmaplua status` | 看工程修订、服务端脚本数、热编译计数、客户端应用进度。 |
| `/GFBsMain gmaplua restart server` | 重启已启用的服务端入口。 |
| `/GFBsMain gmaplua restart client` | 通知支持重启的在线客户端重启已启用入口。 |
| `/GFBsMain gmaplua restart all` | 两边一起重启，可省略 `all`。 |

工具栏的「重启」也有三种范围。要重启其中一个入口，用右键菜单里的「重启脚本」。`Ctrl+S` 成功后工程会随世界正常保存。备份地图时一起保留存档下的 `data/gfbs_gmaplua.dat`，里面有已发布的脚本工程。虚拟资源另存于 `data/gfbs_gmaplua_res.dat`，备份时把这两个文件一起保留。

## 基础

下面的短例子可以逐段贴到同一个服务端练习脚本。第一次用「启用并实行」，以后替换源码、按 `Ctrl+S` 即可。

### 变量、值和运算

`local` 声明一个局部变量。它从声明处起在当前块内可见，函数里的 `local` 在函数外取不到。不带 `local` 的赋值会写到已有的变量，找不到同名局部变量时会写进当前脚本的全局环境。平常先写 `local`，这样拼错名字容易在编辑器里发现。

```lua
-- 单行注释从两个减号开始
--[[ 这段注释
可以跨行。 ]]
local room = "设施入口"
local visitors = 2
local enabled = true
local reason = nil

visitors += 1
print(room .. " 当前人数", visitors)
print(type(room), type(visitors), type(enabled), type(reason))
```

第二行输出是 `string number boolean nil`。`nil` 表示没有值，`true` 和 `false` 是布尔值。数字用双精度表示，可以写 `0.5`、`1e3`、`0xff8040`、`0b1010`。字符串可用单引号、双引号或 `[[多行文字]]`。`..` 连接字符串，数字也能直接参与拼接。要拼布尔值或空值时，先用 `tostring`。

| 用法 | 运算符 |
| --- | --- |
| 加减、乘除 | `+`、`-`、`*`、`/` |
| 向下取整除、取余、乘方 | `//`、`%`、`^` |
| 等于、不等于、比较 | `==`、`~=`、`<`、`<=`、`>`、`>=` |
| 取反、短路与、短路或 | `not`、`and`、`or` |
| 字符串拼接、长度 | `..`、`#` |
| 用运算结果更新原变量 | `+=`、`-=`、`*=`、`/=`、`//=`、`%=`、`^=`、`..=` |

### 条件与循环

条件里只有 `false` 和 `nil` 算假。`0`、`""` 都算真。`a or b` 会在 `a` 为假时取 `b`，所以用它设置默认值时，显式的 `false` 也会被替换。要保留 `false`，判断 `a == nil`。

```lua
local level = 2
if level >= 3 then
    print("全区报警")
elseif level >= 1 then
    print("现场检查")
else
    print("待机")
end

local label = if level >= 3 then "警报" else "监控"
print(label)
```

第一段 `if` 控制要执行哪几行，需要 `end`。第二段 `if ... then ... else ...` 直接得出一个值，可以放在等号右侧。

```lua
local total = 0
for i = 1, 7 do
    if i % 2 == 0 then
        continue
    end
    total += i
end
print(total) -- 16

local retries = 3
while retries > 0 do
    retries -= 1
    if retries == 1 then
        break
    end
end

repeat
    retries -= 1
until retries == 0
print(retries) -- 0
```

`for i = 1, 7 do` 包含首尾，可用 `for i = 7, 1, -1 do` 倒数。`continue` 进入下一轮，`break` 跳出当前循环。`while` 先判断条件，`repeat ... until` 至少执行一次。要跨游戏 tick 做事，用后面介绍的 `task.wait`，给循环留出挂起点。

### 表既能存列表，也能存配置

```lua
local rooms = {"入口", "机房", "控制室"}
local door = {name = "检修门", open = false}
local other = door
other.open = true
print(rooms[1], #rooms, door["open"]) -- 入口 3 true

table.insert(rooms, "泵房")
for index, name in ipairs(rooms) do
    print(index, name)
end

door.label = "D-01"
door.label = nil
for key, value in pairs(door) do
    print(key, value)
end
```

列表从 `1` 开始。`ipairs` 从 `1` 走到首个空位，`#表` 在本版也取连续前缀的长度。给 `rooms[2]` 赋 `nil` 会挖出空位。想把第二项去掉并让后面补上来，用 `table.remove(rooms, 2)`。`pairs` 枚举现有键值，流程需要固定顺序时用列表。

`door.open` 等于 `door["open"]`。`local other = door` 让两个名字指向同一张表。需要独立副本时建一张新表并复制字段，嵌套表也要按实际需要复制。表可以同时放数字键和字符串键，但建议把有顺序的流程数据留给连续数字键。

### 函数、多返回值和可变参数

```lua
--- 返回名称和等级标签。
local function describe(name, level)
    local label = if level >= 3 then "警报" else "监控"
    return name, label
end

local name, status = describe("控制室", 3)
print(name, status)                      -- 控制室 警报
print(describe("入口", 0))               -- 入口 监控
print((describe("入口", 0)))             -- 入口

local function log(prefix, ...)
    local fields = table.pack(...)
    print(prefix, "参数个数", fields.n)
    print(prefix, ...)
end

log("门控", name, nil, status)
```

用逗号接多个返回值，比如 `local item, count = ...`。处在参数列表或赋值列表最后的调用可展开多个值。套一层括号会只取第一个。可变参数 `...` 可转交给另一个函数，`select("#", ...)` 能数出个数。若用表暂存参数，用 `table.pack` 记录的 `n`，中间有 `nil` 也能用 `table.unpack(fields, 1, fields.n)` 按原个数展开。

用 `:` 可以把对象本身作为第一个参数传给方法。`door:setOpen(true)` 等同于 `door.setOpen(door, true)`。GFBS 的现成接口一般在表上直接用 `.`，比如 `IO.World.Lamp.setPower(true)`。

```lua
local door = {open = false}

function door:setOpen(enabled)
    self.open = enabled
end

door:setOpen(true)
print(door.open) -- true
```

### 类型标注和错误处理

GF-LUA 能解析 Luau 风格的标注，比如 `number`、`boolean`、`string?`、`number | string` 和表类型。IDE 会拿它们做索引、悬停提示和可确定的诊断。执行时，变量仍按它实际存着的值运算。想在函数入口要求某种类型，写 `assert` 或显式分支。原生 API 也会在调用时校验自己需要的参数。

```lua
type DoorConfig = {id: string, delay: number}
local config: DoorConfig = {id = "D-01", delay = 40}

local function seconds(ticks: number): number
    return ticks / 20
end

print(config.id, seconds(config.delay)) -- D-01 2

local function readDelay(input: string): number
    local value = tonumber(input)
    assert(value and value >= 0, "延时必须是非负数字")
    return value
end

local ok, result = pcall(readDelay, "两秒")
if ok then
    print("延时", result)
else
    print("配置没读进去", result)
end
```

`type`、`export type` 和 `value :: Type` 用于标注。要把字符串转换成数字，用 `tonumber(value)`，转换失败时得到 `nil`。`pcall(fn, ...)` 成功时返回 `true` 和函数结果，报普通执行错误时返回 `false` 和原因。指令、内存等运行限制仍由 VM 执行。用它保护可能失败的一小段调用，报错时把有用的信息写进输出。

### 本版标准库速查

| 库 | 已提供的名称 |
| --- | --- |
| 全局 | `type`、`tostring`、`tonumber`、`assert`、`error`、`select`、`next`、`pairs`、`ipairs`、`pcall`、`unpack` |
| `math` | `abs`、`floor`、`ceil`、`sqrt`、`sin`、`cos`、`atan2`、`min`、`max`、`clamp`、`random`、`pi`、`huge` |
| `string` | `len`、`lower`、`upper`、`sub`、`find`、`rep` |
| `table` | `insert`、`remove`、`pack`、`unpack`、`concat` |
| `coroutine` | `create`、`resume`、`yield`、`status` |
| `task` | `spawn`、`wait`、`waitSeconds`、`parallel`、`await` |

`string.sub` 的位置从 1 开始，包含结束位置，负数从末尾算起。`string.find` 做字面搜索，返回开始和结束位置，找不到时返回 `nil`。本版的字符串长度和索引按 UTF-16 代码单元算。一般汉字占一个位置，`😀` 这样的字符占两个。`table.concat` 适合拼连续的字符串或数字列表。

```lua
local first, last = string.find("D-01 / D-02", "D-02")
print(first, last, string.sub("D-01 / D-02", first, last)) -- 8 11 D-02
print(string.len("机房"), #"😀")                         -- 2 2
print(table.concat({"入口", "机房", "出口"}, " / "))
```

从 Roblox 或其他 Lua 宿主移植脚本时，先用这里的库和游戏内补全核对。`game`、`Instance`、`io`、`os` 在 GMAP-LUA 的环境里默认为 `nil`。`print` 和 `IO` 下的原生 API 由 GMAP-LUA 的运行侧提供。

## 进阶

### 先把配置放到模块里

写同一张图的灯光脚本、调试脚本和客户端表现时，坐标和档位很容易各写一份。可以让一个共享模块返回表，由两边的入口各自读它。

新建 `tutorial/palette.lua`，类型选「共享模块」，贴入下面的代码，右击「启用模块」。

```lua
local palette = {normal = 0, alert = 20}

--- 根据警戒等级选取对比度。
function palette.contrast(level: number): number
    return if level >= 3 then palette.alert else palette.normal
end

return palette
```

新建服务端脚本 `tutorial/check-palette.lua`，然后「启用并实行」。输出应是 `警戒对比度 20`。回到模块把 `alert` 改成 `35` 并保存，依赖它的入口会重启，输出 `警戒对比度 35`。

```lua
local palette = require("./palette.lua")
print("警戒对比度", palette.contrast(3))
```

`./palette.lua` 从当前脚本的目录解析。`/tutorial/palette.lua` 从工程根开始，`../` 可以回上一层。引用的路径要与资源管理器里的完整名字相同。`require` 的参数直接写字符串字面量，`require(path)`、循环依赖和从客户端引用服务端模块都会被拒绝。

同一入口的实例首次加载模块时会执行模块顶层代码。以后 `require` 同一文件会拿回缓存的结果，通常是一个表或函数。每个入口实例有自己的缓存。两个入口虽读同一个共享模块文件，改动表字段只会改动当前实例的那一份。在模块里显式 `return` 要导出的值，方便调用者读，也方便 IDE 补全成员。客户端运行包会下发已启用的客户端入口和它们能加载到的模块源码，服务端专用的流程和数据就放在服务端脚本或服务端模块里。

### 让两个入口脚本互相调用

把值或函数放在共享模块里，适合重复利用代码。如果已经有一个运行中的入口持有门控状态，另一个入口可用 `IO.Scripts` 直接向它查询。调用目标要先启用，并执行到 `export`。路径按资源管理器里显示的完整文件名填，例如 `tutorial/power-server.lua`。

| 发起方 → 接收方 | `call` 的 `side` | `player` 位置 | 接收方的导出范围 |
| --- | --- | --- | --- |
| 服务端 → 服务端 | `"server"` | `nil` | 默认 `"local"` 即可。 |
| 客户端 → 客户端 | `"client"` | `nil` | 默认 `"local"` 即可，两个入口在同一个客户端。 |
| 服务端 → 客户端 | `"client"` | 在线玩家的名字或 UUID | `"server"`。 |
| 客户端 → 服务端 | `"server"` | `nil` | `"operator"` 允许 OP3+ 玩家，`"public"` 允许支持该协议的已连接玩家。 |

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.Scripts.export(name, callback, access?)` | `true`。发布当前入口的处理器，同名再次导出会替换旧处理器。 |
| `IO.Scripts.unexport(name)` | `boolean`。撤回本入口的导出。 |
| `IO.Scripts.call(side, path, name, player?, ...)` | 调用句柄。后续传参时，记得为不使用的 `player` 留一个 `nil`。 |
| `IO.Scripts.await(handle)` | 挂起当前协程，返回 `"ok", ...` 或 `"error", message`。 |
| `IO.Scripts.result(handle)` | 可轮询，未完成返回 `"pending"`。完成结果只能领取一次。 |
| `IO.Scripts.cancel(handle)` | `boolean`。丢弃本入口的调用结果。已在远端执行的操作可能已经生效。 |

先启用服务端脚本 `tutorial/power-server.lua`。这段代码允许玩家查询两个机房，并根据服务端确认的玩家身份留下日志。

```lua
local circuits = {A = true, B = false}

IO.Scripts.export("readPower", function(origin, sector)
    assert(type(sector) == "string" and circuits[sector] ~= nil, "未知机房")
    print("电网查询", origin.player or origin.side, sector)
    return {sector = sector, enabled = circuits[sector]}
end, "public")
```

再启用客户端脚本 `tutorial/power-client.lua`。切到「客户端」输出，应该能看到 `A 已通电`。同样的调用放到服务端入口时，`side` 仍填 `"server"`，可以直接查询本地入口。

```lua
local call = IO.Scripts.call("server", "tutorial/power-server.lua", "readPower", nil, "A")
local status, result = IO.Scripts.await(call)
if status == "ok" then
    print(result.sector, if result.enabled then "已通电" else "已断电")
else
    print("查询失败", result)
end
```

服务端处理器可用 `origin.player` 和 `origin.operator` 判断跨侧来访者。玩家提交的参数要按用途校验。参数和返回值可用有限数值、字符串、布尔、`nil` 和有界嵌套表。处理器可用 `task.wait` 并返回多个值。调用最多等待 200 游戏 tick，目标停止、连接变化或发布了新的客户端运行包时也可能返回错误。

### 把一份玩家设置存到虚拟文件

打开 IDE 的「资源」，先选「客户端模板」。在「虚拟路径」写 `tutorial/profile.json`，点「打开」。把模式切到「可写 JSON」，输入下面的内容并「保存」。

```json
{"visits": 0, "markers": []}
```

接着新建客户端脚本 `tutorial/profile.lua`，启用后切到客户端输出看访问计数。再次重启入口或重新进服时，数字会从上次保存的值继续累加。

```lua
local path = "tutorial/profile.json"
local profile = assert(IO.Files.readJSON(path), "请先发布客户端模板")
profile.visits += 1
local request = IO.Files.writeJSON(path, profile)
local status, reason = IO.Files.result(request)
while status == "pending" do
    task.wait(1)
    status, reason = IO.Files.result(request)
end
assert(status == "ok", reason)
print("已保存访问次数", profile.visits)
```

去「客户端实例」填你的玩家 UUID，再打开同一路径，可以看到覆写后的值。换成另一位玩家的 UUID，可查看或编辑对方的实例，离线也可以。用「重置」移除该实例的覆盖，就会恢复模板的内容。服务端使用同样的读写函数，路径查的是「服务端实例」，写入成功直接返回 `true`。

模板供没有覆盖值的实例读取。修改实例时，模板会保留原来发布的内容。JSON 模板可以设成只读，OP3+ 仍可在 IDE 中编辑相应的 JSON 实例。其他后缀可以在「资源」面板里发布 UTF-8 文本模板，脚本通过 `IO.Files.read` 读取。资源正文集中存到世界的 `data/gfbs_gmaplua_res.dat`，虚拟路径写成 `tutorial/profile.json` 这样的形式。

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.Files.list(prefix?)`、`IO.Files.stat(path)` | 两侧 | 当前可见路径列表。详情包含 `writable`、`overridden`、`json`、`bytes`，缺失时为 `nil`。 |
| `IO.Files.read(path)`、`IO.Files.readJSON(path)` | 两侧 | UTF-8 原文或解码后的 Lua 值。缺失时为 `nil`。 |
| `IO.Files.write(path, jsonText)`、`IO.Files.writeJSON(path, data)` | 两侧 | 保存严格 JSON 原文或 Lua 数据。可直接创建新 JSON 路径。服务端返回 `true`，客户端返回请求编号。 |
| `IO.Files.reset(path)` | 两侧 | 清除本实例的 JSON 覆盖。没有模板时恢复为缺失。返回方式与写入相同。 |
| `IO.Files.result(request)` | 客户端 | `"pending"`、`"ok"` 或 `"error", message`。也可监听 `file.result` 收确认。 |
| `IO.JSON.encode(data)`、`IO.JSON.decode(text)` | 两侧 | 只做序列化或反序列化，供脚本处理 JSON 数据。 |
| `IO.JSON.array(table?)`、`IO.JSON.object(table?)` | 两侧 | 显式指定数组或对象。空数组和空对象也能分别保存为 `[]` 和 `{}`。 |
| `IO.JSON.nullValue()`、`IO.JSON.isNull(value)` | 两侧 | 使用专门的标记保存和识别 JSON 的 `null`。 |

每份资源正文最多 **24 KiB**，每个模板分区和实例分区最多 **24** 项，整个世界的资源正文与路径合计最多 **16 MiB**。保存冲突时重新「打开」路径取得当前实例，再合并修改。需要保存精确的长整数时，可将它写成 JSON 字符串，或使用原文接口，因为解码后的 Lua 数字是双精度。

### 用事件驱动脚本

入口执行到末尾以后，已经登记的监听器继续生效。`IO.Events.on(event, callback)` 返回监听 ID。同一个函数可以订阅多个事件，`IO.Events.off(subscription)` 只撤掉对应的一项。GMAP-LUA 会在之后的调度中执行回调，所以需要在事件发生前启用脚本。

普通消息先进入事件队列，由常规心跳推进。同一脚本里的消息回调按入队顺序开始。如果第一个回调用 `task.wait` 跨 tick 等待，后面的回调可以先做完。重启或停用入口时，脚本尚未执行的事件和正在跑的任务也会清掉。

下面是服务端的 `tutorial/first-break.lua`。启用后按 `F9` 回游戏，在练习场拆两个方块。服务端 `logs/latest.log` 只会记录第一个方块的坐标，随后监听器自行解除。

```lua
local subscription
subscription = IO.Events.on("block.break", function(x, y, z, dimension)
    if subscription == nil then
        return
    end
    IO.Events.off(subscription)
    subscription = nil
    print("第一个破坏坐标", x, y, z, dimension)
end)
```

回调捕获了外层的 `subscription`。这种能记住外层局部变量的函数叫闭包。写成先声明、再赋值，回调就能取到正确的 ID。解除监听后把它设为 `nil`，已经排队的回调也会通过检查直接返回。地图脚本里可以用同样的办法记当前关卡阶段、门的目标状态或等待处理的任务句柄。重启入口会重新初始化这些值。

### 用 Class Hook 监听游戏事件

`IO.ClassHook` 可以监听当前运行侧已开放的游戏事件。订阅时填完整 Java 类名，回调里会收到一张普通 Lua 表。Forge 或 GFBS 子系统发布对应事件后，Class Hook 通过反射读取白名单内的快照字段。Class Hook 的观察范围限于这些事件，脚本没有拦截 Java 方法或注入字节码的入口。账号验证、会话凭据和 RCON 等类均不在可订阅目录里。

不知道可以监听什么，就在要运行的那一侧新建脚本，先把目录打出来。类名区分大小写，像 `ChunkEvent$Load` 这样的内部类名要保留 `$`。

```lua
for _, entry in ipairs(IO.ClassHook.list()) do
    print(entry.className, table.concat(entry.fields, ", "))
end
```

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.ClassHook.list()` | 当前运行侧的数组。每项有完整类名 `className` 和字段名数组 `fields`。 |
| `IO.ClassHook.on(className, callback)` | 返回数字监听 ID。回调收到一份独立的事件快照。类名未开放时会报错。 |
| `IO.ClassHook.off(subscription)` | `boolean`。撤下本实例的 Class Hook 监听，取消还未开始的回调。已开始的回调可继续运行。 |

Class Hook 和普通事件、时钟连接共用每个入口最多 `64` 项的订阅额度。回调随后由 GF-LUA 调度，修改收到的表只影响自己的数据。启用以前发生的事件不会补发，原事件也无法在回调里取消。重启或停用入口会清理监听，客户端切换关卡或断线也会清理对应运行时。用 `IO.Clients.emit` 发送同名字符串时，接收点仍是 `IO.Events.on`，它不会触发 Class Hook。

| 类名 | 运行侧 | 回调字段 |
| --- | --- | --- |
| `net.minecraftforge.event.level.BlockEvent$BreakEvent` | 服务端 | `x`、`y`、`z`、`dimension`、`player`。坐标是方块位置，`player` 是 UUID。 |
| `net.minecraftforge.event.level.BlockEvent$EntityPlaceEvent`、`net.minecraftforge.event.level.BlockEvent$EntityMultiPlaceEvent` | 服务端 | 同上。多方块放置给出事件的主位置。放置者不是玩家时，`player` 为 `nil`。 |
| `net.minecraftforge.event.entity.player.PlayerEvent$PlayerLoggedInEvent`、`net.minecraftforge.event.entity.player.PlayerEvent$PlayerLoggedOutEvent`、`net.minecraftforge.event.entity.player.PlayerEvent$PlayerRespawnEvent` | 服务端 | `player`、`dimension`。 |
| `net.minecraftforge.event.entity.player.PlayerEvent$PlayerChangedDimensionEvent` | 服务端 | `player`、`from`、`to`。后两项是出发和到达的维度 ID。 |
| `net.minecraftforge.event.level.LevelEvent$Unload` | 服务端 | `dimension`。 |
| `org.lytharalab.gfbs.main.api.LampGridEvent` | 服务端 | `dimension`、`change`、`powered`、`instability`、`flashTicks`、`emergencyPowered`。`change` 为 `POWER`、`FLASH` 或 `INSTABILITY`。 |
| `net.minecraftforge.event.level.ChunkEvent$Load`、`net.minecraftforge.event.level.ChunkEvent$Unload` | 客户端 | `x`、`z`、`dimension`。坐标以区块为单位。 |

#### 实作只记录一次电网闪烁

在练习世界的主世界摆几盏 GFBS 灯具。新建服务端脚本 `tutorial/lamp-hook.lua`。启用后，脚本会先挂上监听，再触发一次短闪。输出里能看到 `电网闪烁` 和当时的电网快照。监听在写出第一条匹配记录时解除。保存或重启脚本可以再试一次。

```lua
local dimension = "minecraft:overworld"
local subscription
subscription = IO.ClassHook.on("org.lytharalab.gfbs.main.api.LampGridEvent", function(event)
    if event.dimension ~= dimension or event.change ~= "FLASH" then
        return
    end
    IO.ClassHook.off(subscription)
    print("电网闪烁", event.dimension, event.powered, event.flashTicks)
end)

IO.World.Lamp.flash(20, 4, dimension)
```

#### 实作观察当前客户端的新区块

新建客户端脚本 `tutorial/chunk-hook.lua`，启用后走到会加载新区块的地方。在「客户端」输出看第一条记录。回调里的 `x`、`z` 乘以 `16` 就是那个区块西北角的方块坐标。已经加载的区块要等下一次加载才会触发。

```lua
local subscription
subscription = IO.ClassHook.on("net.minecraftforge.event.level.ChunkEvent$Load", function(event)
    IO.ClassHook.off(subscription)
    print("加载了区块", event.dimension, event.x, event.z)
end)
```

### 心跳与帧回调

`IO.RunService` 和 `RunService` 都可以使用。`:Connect(callback)` 返回本脚本拥有的连接，调用 `connection:Disconnect()` 解除订阅。

| 信号 | 运行侧 | 回调参数 | 适合用在 |
| --- | --- | --- | --- |
| `Heartbeat` | 两侧 | `deltaSeconds` | 按经过时间推进脚本状态。服务端使用 tick 间空闲窗口，客户端由绘制循环驱动。 |
| `Tick` | 两侧 | `deltaSeconds, tick` | 跟随 Minecraft 游戏 tick。编号从当前运行时开始计数。 |
| `GTick` | 服务端 | `deltaSeconds, tick, grantedTick, pendingAfterTick` | 观察 GFBS-Ticker 的当前编号、已授权编号和积压数。回调在服务端主线程执行，可以调用服务端游戏 API。 |
| `PreRender` / `RenderStepped` | 客户端 | `deltaSeconds, partialTick` | 绘制前更新本地表现。两个名字对应同一个信号，选一个即可。`partialTick` 是游戏 tick 的插值进度。 |

每条连接同一时间只运行一个回调。执行机会不足时，待执行的样本会合并，回调获得执行机会后使用最新样本。可以用 `deltaSeconds` 累计时间。没有前置样本时，第一次收到的秒差为 `0`。帧回调内的挂起会在后续帧续跑。关闭脚本、重启脚本或离开当前客户端关卡会清理对应连接。

新建服务端脚本 `tutorial/clock-server.lua`。启用后在输出面板看两秒内分别收到多少次 Heartbeat、Tick 和 GTick。低负载时，两秒内约有 120 次心跳和 40 次游戏 tick，实际值随机器负载变化。

```lua
local heartbeats, ticks, gticks = 0, 0, 0
local gtickBacklog = 0

local heartbeat = RunService.Heartbeat:Connect(function()
    heartbeats += 1
end)
local tick = RunService.Tick:Connect(function()
    ticks += 1
end)
local gtick = RunService.GTick:Connect(function(dt, number, granted, pending)
    gticks += 1
    gtickBacklog = pending
end)

local elapsed = task.waitSeconds(2)
heartbeat:Disconnect()
tick:Disconnect()
gtick:Disconnect()
print("服务端时钟采样", elapsed, "秒", heartbeats, ticks, gticks, "GTick 积压", gtickBacklog)
```

新建客户端脚本 `tutorial/clock-client.lua`。启用后回到游戏画面，等待客户端输出。帧计数随 FPS 变化，累计的秒差可用来驱动画面插值。

```lua
local frames = 0
local renderSeconds = 0
local frame = IO.RunService.PreRender:Connect(function(deltaSeconds)
    frames += 1
    renderSeconds += deltaSeconds
end)

task.waitSeconds(2)
frame:Disconnect()
print("客户端帧采样", frames, "帧", renderSeconds, "秒")
```

### 计时、协程和并行

`task.spawn(fn, ...)` 将一个函数排进本侧调度队列。它适合在游戏线程分步骤做事，可以调用本侧的游戏 API。`task.wait(n)` 暂停当前任务，其他任务仍可推进。无参数时等一 tick，`n` 允许 `0` 到 `72000`，实际至少等一 tick。游戏正常跑 20 TPS 时，`20` tick 约一秒。

`task.waitSeconds(seconds)` 按单调时钟计时，参数范围为 `0` 到 `3600`，返回等待期间经过的秒数。省略参数或传入 `0` 时，等到任务下一次获得调度机会。跟随红石或游戏进度的等待用 `task.wait(n)`，按现实时间计时的间隔用 `task.waitSeconds(seconds)`。这两个等待函数都在运行侧的游戏线程使用。

```lua
task.spawn(function()
    print("开始倒数")
    for remaining = 3, 1, -1 do
        print(remaining)
        task.wait(20)
    end
    print("到点")
end)

print("入口已完成")
```

`coroutine` 适合手动推进有暂停点的流程。创建后用 `resume` 启动。`yield` 把值交回调用方，下一次 `resume` 传的值会成为暂停处 `yield` 的返回值。

```lua
local sequence = coroutine.create(function(start)
    local extra = coroutine.yield(start + 1)
    return extra + 2
end)

local ok, value = coroutine.resume(sequence, 5)
print(ok, value, coroutine.status(sequence)) -- true 6 suspended
ok, value = coroutine.resume(sequence, 10)
print(ok, value, coroutine.status(sequence)) -- true 12 dead
```

`task.parallel` 把纯计算交给 JVM 工作线程。先提交彼此独立的任务，再用 `task.await` 取结果。等待期间，当前 Lua 任务挂起，游戏线程仍可处理其他脚本和世界更新。一个运行时的脚本共享两个工作线程，适合把一批数据分成几份计算。并行入口的函数可以 `return` 多个值，由 `await` 一并取回。

```lua
local function sumSquares(first, last)
    local total = 0
    for i = first, last do
        total += i * i
    end
    return total
end

local left = task.parallel(sumSquares, 1, 100)
local right = task.parallel(sumSquares, 101, 200)
local leftSum = task.await(left)
local rightSum = task.await(right)
print(leftSum + rightSum) -- 2686700
```

传入的参数和闭包捕获的值都复制到隔离的 Lua 状态。结果也会复制回来。下面这段仍在游戏线程 `print`，可以看到工作线程改的是自己的表。

```lua
local settings = {bias = 7}
local job = task.parallel(function(amount)
    settings.bias += amount
    return settings.bias
end, 5)

print(task.await(job), settings.bias) -- 12 7
```

工作线程可用纯计算标准库和本侧可达的纯数据模块。`World`、`Events`、`print`、渲染与命令等宿主接口要在游戏线程用。返回普通的布尔值、数字、字符串、`nil` 或由这些值组成的表。任务句柄、协程和原生函数不能当数据传过去。要捕获 `await` 的普通执行错误，可以把 `return task.await(job)` 放在自己的 Lua 函数里，再用 `pcall` 包这层函数。

### 断点停在哪里，就看哪里的值

新建服务端脚本 `tutorial/debug.lua`，发布并启用。直接执行时输出 `结果 28`。

```lua
local settings = {base = 8}

local function compute(amount)
    local offset = settings.base
    return amount * 2 + offset
end

local result = compute(10)
print("结果", result)
```

1. 点 `local result = compute(10)` 这一行的行号左侧，或把光标放在这里按 `Ctrl+B`。
2. 切到「调试器」，点「重跑」。入口先暂停，按 `F5` 继续到断点。这时 `result` 还没被赋值。
3. 在「监视」输入 `settings.base`，能读到 `8`。按 `F7` 进入 `compute`，此时可以看参数 `amount`。用 `F8` 执行一条语句，再看 `offset`。
4. 按 `Shift+F7` 返回调用处。停到 `print` 之前再看 `result`，它会是 `28`。按 `F5` 跑完，再点「分离」结束这次调试。

| 操作 | 用法 |
| --- | --- |
| 附加 | 连到选中入口的现有实例，适合等它命中事件回调。 |
| 重跑 | 重新执行已发布的入口并先停在开头，顶层代码会再跑一遍。 |
| `F5` / `F6` | 暂停时继续／请求在下一条语句暂停。未暂停时，`F5` 发起重跑。 |
| `F7` / `F8` / `Shift+F7` | 步入／步过／步出。`F10` 也能步过。 |
| 分离／停止 | 分离恢复正常执行。停止会释放当前实例，可在确认后重启已发布版本。 |

断点也可以下在入口会加载的模块里。调用栈能切观察帧，变量区能看局部变量、闭包捕获值和表预览。监视适合 `settings.base`、`values[2]`、`settings["base"]` 这样的路径。像 `compute(10)` 这样的任意表达式直接在练习脚本里通过 `print` 检查。

调试使用已发布的源码，标签页有草稿时注意面板提示。附加期间，当前实例在游戏线程走解释执行，其他脚本和世界继续跑。服务端同一时间有一个服务端调试会话，暂停超过 2400 tick 会自动分离。工作线程内的 `task.parallel` 代码用返回值或单独的纯函数练习来排查，断点盯游戏线程上的提交与取结果位置。

### 和队友一起改同一张地图

同服的 OP3+ 玩家打开 IDE 后，底部「协作」显示当前编辑者、颜色和正在看的文件。点成员可跳转，打开同一文件时还能看到队友的光标与选区。收起 IDE 会离开在线编辑列表。

同一文件上分开的改动会自动合并。两人改到同一段时，用右键菜单「解决协作冲突」或 `Ctrl+Shift+R` 打开对照。可以「采用团队草稿」，也可以确认「保留并同步我的草稿」。要保留双方各一部分时，从对照里复制需要的段落再手动合并。收到队友改动时，该文件旧的撤销快照会清掉，以免一次撤销覆盖队友刚输入的文字。

协作草稿能在本次世界运行期间续上。需要进存档并给玩家执行的版本，靠 `Ctrl+S` 验证并发布。发布遇到修订冲突时，先确认当前文件和队友草稿，再重试。保存前可以在「问题」看本地诊断，发布时以服务器验证结果为准。

### 长时间运行时的边界

- 每个文件最多 **48 KiB UTF-8**，工程源码合计最多 **2 MiB**，文件和目录合计最多 **256** 项。每侧入口最多 **64** 个。拆模块时同时考虑源码大小和依赖关系。
- 输出面板保留当前连接最近 **600** 条消息。高频 `print` 会限流。调试循环时可以每隔几十 tick 打一次摘要，或只在状态变化时输出。
- 热点 GF-LUA 函数可转成 JVM 字节码，让 HotSpot 继续优化，执行预算和源码位置仍有效。函数够热且有可编译路径才会使 `/GFBsMain gmaplua status` 的计数上升。一个只注册事件的短脚本显示 `0` 很正常。

常规心跳每轮共享最多 **262,144** 条 VM 指令。客户端帧回调每帧共享最多 **131,072** 条 VM 指令，帧回调与同一帧的心跳还共用客户端时间上限。调度器根据可运行的脚本分配指令和时间，按实耗扣除并轮转，空闲脚本的份额可以留给仍有工作的脚本。游戏线程的单个 Lua 任务累计执行超过 **16,000,000** 条指令会触发失控保护。持续运行的长循环可以定期调用 `task.wait` 或 `task.waitSeconds` 挂起并重置计数。

原生宿主操作仍按游戏 tick 计配额。耗尽时，支持排队的调用会等到后续 tick，要求同步完成的调用可能报错。每次原生调用的实际耗时还取决于 Minecraft 或目标模组的实现。涉及大量方块时，用 `IO.World.fill` 的分批路径。

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `server.gfbs.gmaplua.enabled` | 开 | 控制地图脚本运行和发布，关闭时仍可打开工程。 |
| `server.gfbs.gmaplua.jit` | 开 | 服务端热编译。切换会重建运行时。 |
| `server.gfbs.gmaplua.tick_us` | `8000` | 服务端单次心跳时间上限，范围 `200–20000` 微秒，受 tick 间空闲时间限制。 |
| 客户端设置 `gmaplua.jit` | 开 | 当前客户端的热编译开关。 |
| 客户端设置 `gmaplua.tick_us` | `5000` | 客户端单帧脚本时间上限，范围 `150–12000` 微秒，随帧间隔调整。 |

从旧版升级时，已保存的 `tick_us` 数值继续生效。表中的默认值适用于没有已保存数值的配置。

## 原生 API

下面的签名中，`?` 表示该参数可省略，`...` 表示可再传多个值。服务端的 `dimension` 省略时取 **主世界**。要操作玩家所在维度，使用事件拿到的维度 ID，或明确传 `minecraft:the_nether` 等完整 ID。客户端读的是当前关卡。只要接口里有 `player`，就填在线玩家的游戏内账号名或 UUID 字符串。`uuid` 则是实体 UUID。

API 的三种失败情况要分开看。`false` 通常是操作没生效，`nil` 可以代表没有结果，参数错误或目标不可用则可能抛异常。每个函数的约定在表里注明。先输入 `IO.` 并按 `Ctrl+Space` 选命名空间。已经知道要操作的对象时，可以直接在 `IO.World.Redstone.`、`IO.CCT.Periph.` 等位置补全当前运行侧的函数。1042 的短名称继续可用，下面的代码使用 `IO` 下的完整路径。

### 世界与命令

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.World.getBlock(x, y, z, dimension?)` | 两侧 | 方块注册 ID，如 `minecraft:stone`。服务端要求坐标为整数且区块已加载。客户端会向下取整，越界或区块未加载时为 `nil`，指定维度时须等于当前维度。 |
| `IO.World.setBlock(x, y, z, block, dimension?)` | 服务端 | `boolean`。用方块 ID 的默认状态放置，`minecraft:air` 可清空。 |
| `IO.World.setBlockProperty(x, y, z, property, value, dimension?)` | 服务端 | `boolean`。修改现有方块状态。属性名与属性值都传字符串，比如 `"lit", "true"` 或 `"facing", "north"`。 |
| `IO.World.fill(x1, y1, z1, x2, y2, z2, block, dimension?)` | 服务端 | 任务 ID 字符串。两角都计入，最多 `32768` 格，分 tick 执行。两端坐标须有效并已加载，处理中遇到不可写的位置会跳过。监听 `world.fillDone` 取结果。 |
| `IO.World.getTime(dimension?)` | 两侧 | 数字，世界日时间，单位 tick。客户端直接写 `IO.World.getTime()`。 |
| `IO.World.setTime(ticks, dimension?)` | 服务端 | `true`。设置日时间，使用非负整数。`0` 对应一天开始，`6000` 对应正午。 |
| `IO.World.setWeather(weather, durationTicks, dimension?)` | 服务端 | `true`。天气填 `clear`、`rain` 或 `thunder`，持续 `1–720000` tick。 |
| `IO.World.dimension(dimension?)` | 两侧 | 当前关卡的维度 ID。服务端可指定维度，省略时为主世界。 |
| `IO.World.GameRules.get(name)` | 服务端 | 当前规则值，常见为布尔值或数字，其余已注册类型返回序列化的字符串。未知规则会报错。 |
| `IO.World.GameRules.set(name, value)` | 服务端 | `true`。布尔规则传 `true`/`false`，整数规则通常允许 `0–4096`，`randomTickSpeed` 只允许 `0–32`。命令执行与管理相关规则受保护。 |
| `IO.World.Commands.run(command, dimension?)` | 服务端 | 数字，命令执行结果。允许有一个开头的 `/`，用脚本的 OP3 身份在指定维度执行。 |

查世界时还可以用以下服务端接口。方块属性都按注册时的字符串表示，例如 `"west"`、`"true"`。

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.World.getDimensions()` | 已知维度 ID 列表。 |
| `IO.World.getGameTime(dimension?)`、`IO.World.getWeather(dimension?)` | 游戏总 tick，或 `clear`、`rain`、`thunder`。旧的 `getTime` 还是世界日时间。 |
| `IO.World.isLoaded(x, y, z, dimension?)` | 坐标是否在世界内且对应区块已加载。 |
| `IO.World.getBlockState(x, y, z, dimension?)` | 方块 ID 和属性表。 |
| `IO.World.setBlockState(x, y, z, block, properties, dimension?)` | 一次写入方块和状态属性，返回 `boolean`。 |
| `IO.World.breakBlock(x, y, z, drops, dimension?)` | 破坏方块，`drops` 指定是否产生掉落物。返回是否成功。 |
| `IO.World.getBiome(x, y, z, dimension?)`、`IO.World.getLight(x, y, z, dimension?)` | 生物群系 ID，或两个亮度值 `blockLight, skyLight`。 |

`IO.World.Commands.run` 在指定维度用地图脚本的 OP3 命令身份运行，原版命令自己的参数和权限规则仍会生效。这版允许下列 34 个命令根。

| 用途 | 命令根 |
| --- | --- |
| 进度、玩家和实体 | `advancement`、`attribute`、`clear`、`damage`、`effect`、`enchant`、`experience`、`gamemode`、`kill`、`list`、`recipe`、`ride`、`spawnpoint`、`spectate`、`teleport` |
| 演出、提示和计分 | `bossbar`、`particle`、`playsound`、`say`、`scoreboard`、`stopsound`、`tag`、`team`、`teammsg`、`tell`、`tellraw`、`title`、`trigger` |
| 世界设置 | `defaultgamemode`、`difficulty`、`setworldspawn`、`time`、`weather`、`worldborder` |

命令最多 512 字符，用单行书写。命令树的重定向仍会被拒绝，例如显式写 `tellraw`、`teleport`，避免用依赖重定向的别名或 `execute`。方块、填充、实体生成和 NBT 分别用对应的 `IO.World` 接口。

比如要验证服务端入口，既能在输出里看数值，也能让它往游戏聊天发一条消息。下面的三行建成服务端脚本即可。

```lua
print("当前日时间", IO.World.getTime())
print("昼夜是否推进", IO.World.GameRules.get("doDaylightCycle"))
IO.World.Commands.run("say GMAP-LUA 世界接口测试完成")
```

#### 实作一小段彩色地砖

找一块空地，按 `F3` 抄下你脚下一排三个可替换方块的起点坐标。把下面的 `0, 64, 0` 换成这组坐标，在附近启用 `tutorial/fill.lua`，类型选服务端脚本。

```lua
local x, y, z = 0, 64, 0
local dimension = "minecraft:overworld"
local pendingId
local listener

listener = IO.Events.on("world.fillDone", function(id, changed, volume)
    if id ~= pendingId then
        return
    end
    print("地砖已处理", changed, "/", volume)
    IO.Events.off(listener)
end)

pendingId = IO.World.fill(x, y, z, x + 2, y, z, "minecraft:yellow_concrete", dimension)
print("已排队", pendingId)
```

第一次正常改动三格时，输出 `地砖已处理 3 / 3`。重跑时地砖已经是目标方块，`changed` 可以是 `0`。`volume` 是任务请求的体积，`changed` 才是实际发生变动的格数。填充任务取消时已改过的格子会保留。要在地图中反复切换格子，可以把「恢复原状」也做成一个明确的方块变更步骤。

### 读取和输出红石

以下调用全部在服务端脚本里使用。面按世界方向写 `north`、`south`、`east`、`west`、`up`、`down`。`IO.World.getRedstone(x, y, z, dimension?)` 也可查询六面最大输入。

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.World.Redstone.getInput(x, y, z, face?, dimension?)` | 指定一面时读这边相邻方块给当前位置的输入。省略面时取六面最大值。 |
| `IO.World.Redstone.getOutput(x, y, z, face, dimension?)` | 两个数字，方块朝指定方向输出的弱信号与强信号。 |
| `IO.World.Redstone.setOutput(x, y, z, strength, face?, dimension?)` | 设置已经放好的信号源。标靶支持 0–15，拉杆支持 0 或 15，CC 红石中继器支持按面设置 0–15。标靶和拉杆省略面。 |
| `IO.World.Redstone.pulse(x, y, z, strength, ticks, dimension?)` | 让已放好的标靶输出 1–15，经过 1–72000 tick 由原版计划 tick 归零。 |

在主世界放一个标靶。把第一行坐标换成标靶的位置，尽量选一个周围没有其他红石信号的地方。启用下面的脚本，先看东侧一格的输入。两秒后信号应清零；例子多等一 tick 再读，给原版方块 tick 留出执行时间。

```lua
local x, y, z = 0, 64, 0 -- 标靶坐标
local redstone = IO.World.Redstone
assert(redstone.pulse(x, y, z, 12, 40))
print("西侧输入", redstone.getInput(x + 1, y, z, "west")) -- 12
task.wait(41)
print("脉冲结束", redstone.getInput(x + 1, y, z, "west")) -- 0
```

标靶归零还没执行前，重复脉冲或改成持续的非零输出会报错。要长期保持一面模拟输出，可以控制已放置的 CC 红石中继器，用 `setOutput` 传入对应的世界方向。

### 实体、物品和容器

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.World.Entity.spawn(entity, x, y, z, dimension?)` | 服务端 | UUID 字符串，未加入世界时为 `nil`。传实体类型 ID 和加载区块内的整数坐标。X、Z 放到方块中心。 |
| `IO.World.Entity.remove(uuid, dimension?)` | 服务端 | `true`。移除该维度内已加载的非玩家实体。找不到会报错。 |
| `IO.World.Entity.getPosition(uuid, dimension?)` | 服务端 | 三个数字 `x, y, z`。实体须已加载。 |
| `IO.World.Entity.teleport(uuid, x, y, z, dimension?)` | 服务端 | `true`。目标可用小数，在实体所在维度内传送到有效且已加载的位置。 |
| `IO.World.Entity.setVelocity(uuid, x, y, z, dimension?)` | 服务端 | `true`。三个速度分量各在 `-32–32`。 |
| `IO.World.Entity.list(x, y, z, radius, type?, limit?, dimension?)` | 服务端 | 查询附近已加载实体，可按类型过滤并限制条数。 |
| `IO.World.Entity.get(uuid, dimension?)` | 服务端 | 类型、位置、朝向、速度和适用的生命值等信息。 |
| `IO.World.Entity.setRotation(uuid, yaw, pitch, dimension?)` | 服务端 | 设置已加载实体的朝向。 |
| `IO.World.Entity.setHealth(uuid, health, dimension?)` | 服务端 | 设置生物生命值，受该实体当前最大值约束。 |
| `IO.World.Player.list(dimension?)` | 服务端 | 在线玩家的身份与所在维度。 |
| `IO.World.Item.spawn(item, count, x, y, z, dimension?)` | 服务端 | 掉落实体 UUID 字符串，未加入世界时为 `nil`。数量须在 `1` 到该物品的单堆上限。 |
| `IO.World.Item.give(player, item, count)` | 服务端 | 实际放进背包的数量。空间不足时可能少于请求的数量。 |
| `IO.World.BlockEntity.getType(x, y, z, dimension?)` | 服务端 | 方块实体类型 ID，无方块实体时为 `nil`。 |
| `IO.World.BlockEntity.getSize(x, y, z, dimension?)` | 服务端 | 容器槽位总数。 |
| `IO.World.BlockEntity.getItem(x, y, z, slot, dimension?)` | 服务端 | 两个值 `itemId, count`。空槽返回 `minecraft:air, 0`。 |
| `IO.World.BlockEntity.setItem(x, y, z, slot, item, count, dimension?)` | 服务端 | `true`。覆盖一个有效槽位，会校验物品能否放进去和堆叠上限。清空槽位可传 `"minecraft:air", 0`。 |

建了实体以后，把 UUID 留在变量或表里，后面的更新、移动和清理都用这个 ID。下例把盔甲架放到主世界的测试点，打印实际位置，三秒后移除。提前停掉脚本时，记得从世界里清掉仍留着的盔甲架。

```lua
local x, y, z = 0, 65, 0 -- 换成附近留给盔甲架的空格
local stand = assert(IO.World.Entity.spawn("minecraft:armor_stand", x, y, z), "未生成盔甲架")
local px, py, pz = IO.World.Entity.getPosition(stand)
print("盔甲架位置", px, py, pz)
task.wait(60)
IO.World.Entity.remove(stand)
```

方块实体接口要求区块已加载，读写物品还要求该方块实体是可识别的容器。槽位从 **1** 开始。做一个补货箱时，先在试验场放个空箱子，改好下面第一行坐标，贴到服务端脚本。输出应包含 `minecraft:paper 4`。

```lua
local x, y, z = 0, 64, 0 -- 换成主世界空箱子的坐标
assert(IO.World.BlockEntity.getType(x, y, z) == "minecraft:chest", "这里需要放一个普通箱子")
IO.World.BlockEntity.setItem(x, y, z, 1, "minecraft:paper", 4)
local item, count = IO.World.BlockEntity.getItem(x, y, z, 1)
print("第一个格子", item, count)
```

### 查询和编辑原版 NBT

`IO.World.NBT` 在服务端使用原版 SNBT 和 NBT 路径。想保留长整数、字节、原生数组等类型时，直接传入 SNBT 字符串，例如 `9223372036854775807L` 或 `[B;0b,1b]`。

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.World.NBT.query(snbt, path?)` | 所有匹配项的 SNBT 字符串列表，未匹配时为空。 |
| `IO.World.NBT.edit(snbt, operation, path?, value?, index?)` | 在内存中编辑复合标签，返回新 SNBT 和是否变化。 |
| `IO.World.NBT.getBlockEntity(x, y, z, dimension?)`、`IO.World.NBT.getEntity(uuid, dimension?)` | 读取原生存档标签的快照。 |
| `IO.World.NBT.editBlockEntity(x, y, z, operation, path?, value?, index?, dimension?)`、`IO.World.NBT.editEntity(uuid, operation, path?, value?, index?, dimension?)` | 编辑已加载对象的 NBT。返回是否发生变化。 |
| `IO.World.NBT.getStorage(id)`、`IO.World.NBT.editStorage(id, operation, path?, value?, index?)` | 读取和编辑原版命令存储，跨入口和世界保存使用。 |
| `IO.World.NBT.getContainerItem(x, y, z, slot, dimension?)`、`IO.World.NBT.setContainerItem(x, y, z, slot, stackSnbt?, dimension?)` | 按完整的堆栈 SNBT 读取和设置容器物品。 |
| `IO.World.NBT.getPlayerItem(player, slot)`、`IO.World.NBT.setPlayerItem(player, slot, stackSnbt?)` | 对在线玩家的背包进行同样的操作。 |

编辑操作有 `replace`、`merge`、`set`、`remove`、`append`、`prepend`、`insert`。替换根或合并到根时传 `nil` 路径。使用 `insert` 时，NBT 索引从 0 开始，`-1` 表示末尾。背包和容器的槽位从 1 开始，空槽返回 `nil`，写入 `nil` 可清空。实体和方块实体的身份数据、坐标、移动状态等由对应的世界接口管理，玩家实体也有原始 NBT 写入保护。

下面用独立的命令存储 ID 保存一份训练场状态。把这段写进服务端脚本，会输出 `9223372036854775807L`。

```lua
local nbt = IO.World.NBT
local key = "gfbs_main:tutorial"
nbt.editStorage(key, "merge", nil, "{cycle:9223372036854775807L,flags:[B;0b,1b]}")
nbt.editStorage(key, "set", "flags[0]", "1b")
print(nbt.query(nbt.getStorage(key), "cycle")[1])
```

如果要给背包物品加自定义名称等 NBT，用完整堆栈接口。如果要保存玩家的对比度、快捷键选择或游戏进度配置，可以用前面的 `IO.Files`。

### 灯具与电网

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.World.Lamp.get(x, y, z, dimension?)` | 两侧 | 单灯表。坐标用整数。查询只读现有区块，灯具不存在或区块未加载时为 `nil`。 |
| `IO.World.Lamp.getGrid(dimension?)` | 两侧 | 电网表。服务端可指定维度，客户端只能读当前关卡。 |
| `IO.World.Lamp.flash(durationTicks, frequencyHz, dimension?)` | 服务端 | `true`。让指定维度的 GFBS 灯管闪烁。时长 `1–72000` tick，频率大于 `0`、最多 `60` Hz。 |
| `IO.World.Lamp.setPower(enabled, dimension?)` | 服务端 | `true`。打开或关闭该维度的 GFBS 灯管电网，传布尔值。 |
| `IO.World.Lamp.setPowerImmediate(enabled, dimension?)`、`IO.World.Lamp.setInstability(mode, dimension?)` | 服务端 | 立即切换灯管电网，或设置 `NONE`、`SLIGHT`、`LOW`、`HIGH` 不稳定模式。 |

单灯表两侧都有 `lit`、`blockLit`、`emergency` 和 `configuredLight`。服务端的 `lit` 是该灯应达到的亮灭状态，客户端的 `lit` 对应当前显示状态。想看这一侧方块的 LIT 属性就读 `blockLit`，它可能在闪烁或切换期间与 `lit` 不同。客户端另外提供 `emission`，表示该灯目前的发光强度。`configuredLight` 则是灯具点亮时配置的强度。

电网表两侧都有 `powered`、`instability`、`renderMode`，光照模式为 `LEN` 或 `VANILLA`。服务端还有 `flashTicks`、`emergencyPowered` 和 `registeredLamps`，分别表示闪烁或切换的剩余 tick、应急灯是否已进入供电状态、这一维度已登记的灯具数。想知道后续何时有人开关电网、触发闪烁或调整不稳定模式，可监听前面的 `LampGridEvent`。

下面的代码可以分别贴进服务端或客户端脚本。把坐标换成脚边的一盏 GFBS 灯具。在主世界练习时可以省略维度。灯闪的时候对照两侧输出，有时会看到服务端已读到新目标，客户端还在过渡。

```lua
local x, y, z = 12, 64, 8
local grid = IO.World.Lamp.getGrid()
print("电网", grid.powered, grid.instability, grid.renderMode)

local lamp = IO.World.Lamp.get(x, y, z)
if lamp then
    print("灯具", lamp.lit, lamp.blockLit, lamp.configuredLight, lamp.emergency)
    if lamp.emission ~= nil then
        print("当前发光强度", lamp.emission)
    end
end
```

### 设备、镜头、音频和倒计时

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.World.Alarm.setActive(x, y, z, enabled, dimension?)` | 服务端 | `boolean`。设置该位置 GFBS Alarm 的开关。 |
| `IO.World.Alarm.setColor(x, y, z, rgb, dimension?)` | 服务端 | `boolean`。颜色是 `0x000000–0xffffff` 的整数，例如 `0xff8040`。 |
| `IO.World.Alarm.get(x, y, z, dimension?)` | 两侧 | 服务端读手动设置，客户端读应用预设后的有效状态。表中有 `kind`、`active`、`rgb`、`rotating`、`speed`、`sound`、`soundKey`。可用服务端 `setRotating`、`setRotationSpeed`、`setSound` 修改旋转和声音。 |
| `IO.World.Alarm.reset(x, y, z, dimension?)` | 服务端 | `boolean`。恢复该灯的手动默认设置。 |
| `IO.World.Alarm.activatePreset(preset)`、`IO.World.Alarm.getPreset(kind)`、`IO.World.Alarm.deactivatePreset(kind)` | 服务端 | 启用预设时传预设 ID。查询或解除时传 Alarm 类型 ID。`getPreset` 返回该类型当前预设的 ID，无活动预设时为 `nil`。启用和解除返回 `boolean`。 |
| `IO.World.Gate.setOpen(x, y, z, open, dimension?)` | 服务端 | `boolean`。让已注册的门开或关，设备不存在或不能执行时可能返回 `false`。 |
| `IO.World.Gate.get(x, y, z, dimension?)`、`IO.World.Gate.toggle(x, y, z, dimension?)` | 服务端 | 查询门的类型、动作和开关状态，或切换已注册门的开关。 |
| `IO.World.Gate.listTypes()` | 服务端 | 已注册的门类型 ID 数组。 |
| `IO.World.Console.get(x, y, z, dimension?)` | 服务端 | 读取已加载的 3D-CONSOLE 主机，返回 `profile`、`scene` 和 `assignedScene`。找不到主机时为 `nil`，未指定场景时 `assignedScene` 也为 `nil`。 |
| `IO.World.Console.setScene(x, y, z, scene?, dimension?)` | 服务端 | `boolean`。给主机设置已注册的场景 ID，传 `nil` 回到主机默认设置。 |
| `IO.World.Broadcast.get(x, y, z, dimension?)` | 服务端 | 读取该扬声器的 `playing` 指示状态。找不到扬声器时为 `nil`。 |
| `IO.World.Broadcast.play(sound, volume?, pitch?)`、`IO.World.Broadcast.stop()` | 服务端 | `true`。在设施的扬声器上播放或停止广播。`sound` 用声音资源 ID。音量 `0–1`，音高 `0.5–2`，两者缺省均为 `1`。 |
| `IO.FDNN.emit(x, y, z, port, action, value, dimension?)` | 服务端 | 两个字符串 `status, message`。在设备的可发出端口发送信号。`port`、`action` 使用注册 ID，`value` 按端口定义的数据类型解析。 |
| `IO.Camera.setFov(player, fov)` | 服务端 | `true`。设置该玩家的 FOV 调整值，范围 `-100–100`。`0` 恢复原倍率，`100` 约为两倍，`-100` 约为一半。 |
| `IO.Camera.tweenFov(player, fov, seconds)`、`IO.Camera.resetFov(player)` | 服务端 | `true`。用指定秒数过渡到目标，或立即恢复原倍率。过渡时长 `0–120` 秒。 |
| `IO.Camera.pulse(player, amplitude, speed, fadeIn, fadeOut)` | 服务端 | `true`。触发一次镜头震动。振幅 `0–4`，速度 `0–48`，淡入、淡出各 `0–30` 秒。 |
| `IO.Camera.get()` | 客户端 | 本地镜头表，含 `fovMultiplier` 和 `activeShakes`。 |
| `IO.Music.play(player, cue)` | 服务端 | `true`。发出播放请求，使用已有的音乐注册 ID。 |
| `IO.Music.switch(player, cue, mode, seconds)` | 服务端 | `true`。发送换曲请求。`mode` 用 `IMMEDIATE` 或 `FADE_OUT_IN`。服务端接受 `0–120` 秒，客户端播放器将淡入淡出时长限制在 `0.1–10` 秒。 |
| `IO.Music.stop(player)`、`IO.Music.fadeOut(player, seconds)` | 服务端 | 停止或淡出该玩家当前播放的音乐提示。 |
| `IO.Music.get()` | 客户端 | 当前播放状态 `state` 和曲目 ID `cue`。没有当前曲目时，`cue` 为 `nil`。 |
| `IO.Notification.show(player, message)` | 服务端 | `true`。向一个在线玩家显示游戏内通知，正文最多 `256` 个 UTF-16 代码单元，显示约 `3.5` 秒。 |
| `IO.Notification.clear(player)` | 服务端 | `true`。清掉该玩家当前的游戏内通知。 |
| `IO.Countdown.start(seconds)` | 服务端 | 倒计时句柄字符串。时长 `0.05–3600` 秒，全服共用一个设施倒计时，启动新的会替换旧的。 |
| `IO.Countdown.get()` | 服务端 | 当前倒计时的 `handle`、`remainingSeconds`、`paused`。没有倒计时时为 `nil`。 |
| `IO.Countdown.pause(handle)`、`IO.Countdown.resume(handle)` | 服务端 | `boolean`。暂停或继续本脚本启动的当前倒计时。句柄已经被替换时返回 `false`。 |
| `IO.Countdown.stop(handle)` | 服务端 | `boolean`。停止由当前脚本启动且仍匹配句柄的倒计时。 |

设备接口需要真实方块和已加载区块。用 `/GFBsMain fdnn node x y z info` 可以在游戏内确认设备类型、启用状态和链接数。`IO.FDNN.emit` 用你在设备端口上配好的发送端、动作和值。先在 IDE 里把返回的两项都打出来，`SUCCESS` / `ACCEPTED` 表示成功或已接受，`NO_ROUTE`、`OFFLINE`、`REJECTED`、`INVALID` 要结合 `message` 看。坐标找不到设备或端口不可用时，调用会直接报错。

下面是服务端的入场提示。每次有玩家登录时，用事件给出的 UUID 找目标，向该玩家发一条通知，再轻微震动镜头。启用时已经在线的玩家，下次加入时才会触发回调。

```lua
IO.Events.on("player.join", function(uuid, name)
    IO.Notification.show(uuid, "欢迎来到设施，" .. name)
    IO.Camera.pulse(uuid, 0.15, 8, 0.1, 0.3)
end)
```

如果想让全服都看到同一块计时牌，用 `IO.Countdown.start`。下面用服务端脚本起一个十秒的试验倒计时，约三秒后暂停并查看剩余秒数，继续后再停掉。设施已经在用全服倒计时的地图，另开练习世界试这段。

```lua
local handle = IO.Countdown.start(10)
task.wait(60)
if IO.Countdown.pause(handle) then
    local timer = IO.Countdown.get()
    if timer and timer.handle == handle then
        print("暂停时剩余秒数", timer.remainingSeconds)
    end
    task.wait(20)
    IO.Countdown.resume(handle)
    task.wait(20)
end
print("已停表", IO.Countdown.stop(handle))
```

### 读 FDNN 端口、发指令和管理链路

服务端可用 `IO.FDNN.getDevice` 按位置找设备，或用 `IO.FDNN.getById(uuid)` 找在线设备。返回值包含 `uuid`、`type`、`enabled`、坐标及 `ports`。打开一个已配置的设备试试，先打印端口名字、方向和值类型。

```lua
local device = assert(IO.FDNN.getDevice(0, 64, 0), "把坐标换成已加载的 FDNN 设备")
print("设备", device.uuid, device.type, device.enabled)
for id, port in pairs(device.ports) do
    print(id, port.direction, port.valueType)
end
```

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.FDNN.list(dimension?, offset?, limit?)` | 分页列出在线设备，省略维度时包含所有维度。 |
| `IO.FDNN.sample(uuid, port)` | 读取输出端口的采样值和类型。没有样本时，第一个返回值为 `nil`。 |
| `IO.FDNN.send(uuid, port, action, value)` | 直接把动作传给指定在线设备的输入端口，返回 `status, message`。 |
| `IO.FDNN.emit(x, y, z, port, action, value, dimension?)` | 用设备原有的输出链路发送消息，同样返回状态和说明。 |
| `IO.FDNN.getConfig(uuid)`、`IO.FDNN.setConfig(uuid, option, value)` | 读取配置项的当前值、默认值和类型限制，或按设备规则修改配置。 |
| `IO.FDNN.getLinks(uuid, offset?, limit?)` | 列出设备链路，可获取链路 UUID 和两端设备、端口。 |
| `IO.FDNN.link(source, output, target, input)`、`IO.FDNN.unlink(link)` | 创建有方向的持久链路，返回 `boolean, message`。删除时传链路 UUID，返回 `boolean`。 |

`port` 和 `action` 用设备注册的 ID。LONG 值用十进制字符串，COMPOUND 用 SNBT。使用 `send` 或 `emit` 时把返回的两项一起输出，便于定位端口、动作或设备状态导致的失败。

### 调色与 GSE

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.Adjust.set(parameter, value)` | 客户端 | `true`。设置当前脚本拥有的临时调色覆盖。 |
| `IO.Adjust.clear(parameter)` | 客户端 | `true`。清掉当前脚本对该参数的覆盖，回到剩余调色状态。 |
| `IO.Adjust.setPersistent(player, parameter, value)` | 服务端 | `true`。把参数设置写入对应玩家的调色存档。 |
| `IO.Adjust.resetPersistent(player, parameter)` | 服务端 | `true`。将该玩家的一项持久调色恢复为中性值。 |
| `IO.Adjust.isActive()` | 客户端 | `boolean`。当前客户端的调色是否生效。 |
| `IO.Exposure.set(player, exposure)` | 服务端 | `true`。立即设置该玩家的曝光 EV，并记录到玩家调色存档。`0` 是中性。 |
| `IO.Exposure.tween(player, exposure, seconds)`、`IO.Exposure.reset(player)` | 服务端 | `true`。过渡到目标 EV 或立即恢复中性。过渡接口接受 `-4–12` EV 和 `0–120` 秒。 |
| `IO.VirtualExposure.setAlpha(player, alpha)`、`IO.VirtualExposure.setColor(player, rgb)`、`IO.VirtualExposure.reset(player)` | 服务端 | `true`。设置虚拟曝光遮罩的不透明度 `0–1`、颜色 `0x000000–0xffffff`，或重置遮罩。 |
| `IO.VirtualExposure.get()` | 客户端 | 当前遮罩的 `alpha` 和 `rgb`。 |
| `IO.GSE.spawn(effect, x, y, z, dimension?)` | 两侧 | 特效句柄字符串。用注册过的特效 ID。服务端在指定维度创建临时世界效果，客户端在当前关卡创建本地效果。 |
| `IO.GSE.setParam(handle, name, value, dimension?)` | 两侧 | `true`。只能改当前实例持有的特效。参数名及取值按效果定义，接受数值、布尔值或 GSE 参数字符串。 |
| `IO.GSE.get(handle, dimension?)` | 两侧 | 自己创建的特效定义 ID `definition`、持续 tick `durationTicks`、剩余 tick `remainingTicks`。常驻效果的 `durationTicks` 为 `-1`，没有剩余时长字段。实例失效或不归本脚本时为 `nil`。 |
| `IO.GSE.setLifetime(handle, ticks, dimension?)` | 服务端 | `boolean`。把自己创建的特效改为 `1–72000` tick。时长变更时从当前 tick 重新计时，传入相同时长保留原起始时间。 |
| `IO.GSE.remove(handle, dimension?)` | 两侧 | `boolean`。移除自己创建的实例。服务端要在与创建时相同的维度操作。 |

调色参数有 `exposure`、`saturation`、`vibrance`、`contrast`、`vividness`、`sharpness`、`brightness`、`highlights`、`shadows`、`blacks`、`temperature`、`tint`、`gamma`。`exposure` 用 EV，范围 `-4–12`，其他参数按 `-300–300` 的百分比风格数值调节。`0` 是中性。要结束一段临时效果，用 `IO.Adjust.clear` 把这一层交回原来的调色状态。

想先看见一个实际特效，可以在主世界找一处眼睛能看见的空位，填好下方坐标，把它做成服务端脚本 `tutorial/glow.lua`。发布启用时生成带颜色的光斑，40 tick 后回收。

```lua
local x, y, z = 0.5, 65.5, 0.5 -- 换成附近空位，允许小数
local dimension = "minecraft:overworld"
local effect = IO.GSE.spawn("gfbs_main:example_glow_quad", x, y, z, dimension)
IO.GSE.setParam(effect, "intensity", 2.5, dimension)
print("光斑句柄", effect)
task.wait(40)
IO.GSE.remove(effect, dimension)
```

同一个例子用在客户端脚本时，去掉三个 GSE 调用尾部的 `dimension` 参数，只能在你当前关卡看见本地实例。服务端脚本要在已加载区块生成。禁用或重启实例会清理它名下仍存在的临时 GSE。

### 读取 LEN 和 GFBS-RP

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `IO.LEN.get(x, y, z, dimension?)` | 客户端 | 返回 LEN 的 `mode`、`published`、`blockLight`、`sourceEmission`。区块未加载时为 `nil`。当前关卡还没有发布快照时，`published` 为 `false`，后两个数值为 `0`。 |
| `IO.Render.listPasses()` | 客户端 | 已注册的 GFBS-RP 渲染 Pass ID 数组。 |

在灯具旁新建客户端脚本 `tutorial/len-sample.lua`，把坐标换成想采样的方块。点亮灯后重新运行，查看这时已发布的 LEN 方块光。`sourceEmission` 看该位置自身的 LEN 光源亮度，`blockLight` 看传播到该位置的 LEN 方块光。需要原版光照读数时，服务端另有 `IO.World.getLight`。

```lua
local light = IO.LEN.get(12, 64, 8)
if light and light.published then
    print("LEN 光照", light.mode, light.blockLight, light.sourceEmission)
end
print("已注册的渲染 Pass", table.concat(IO.Render.listPasses(), ", "))
```

### DMR 音效和红温特效

这些服务端接口适合在设施演出里查核心效果，也可以和后面列出的 DMR 时间线事件搭配使用。

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.DMR.CoreSound.get()` | 核心音效的 `playing`、`pitch`、`volume`、`minDistance`、`maxDistance`、`tweenRemainingTicks`。 |
| `IO.DMR.CoreSound.setPitch(pitch)` | `boolean`。调整 DMR 核心音效的音高。 |
| `IO.DMR.HotEffect.get()` | 红温特效的 `active`、`heat`、`color`、`intensity`、`radius`、`tweenRemainingTicks`。 |
| `IO.DMR.HotEffect.setHeat(heat)` | `true`。设置红温程度，范围 `0–1`。 |

### 事件和客户端消息

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `print(...)` | 两侧 | 写入日志和 IDE 输出。多个参数用空格分开。 |
| `IO.Events.on(event, callback)` | 两侧 | 数字监听 ID，回调签名见下表。每个入口的 `64` 项订阅额度由普通事件、Class Hook 和时钟连接共用。 |
| `IO.Events.off(subscription)` | 两侧 | `boolean`。移除本实例的监听，找不到该 ID 时为 `false`。 |
| `IO.Clients.emit(event, ...)` | 服务端 | 发出信号的客户端数量。客户端用同名 `IO.Events.on` 接收。 |
| `IO.CCT.Comp.sendViaBridge(x, y, z, computer, topic, ...)` | 服务端 | `boolean`。向主世界这座桥接器当前连接的指定电脑排入 `gfbs_script` 事件。`computer` 是整数电脑 ID。 |

`IO.Clients.emit` 是即时消息。客户端需要装好对应修订，且已经执行到订阅语句。在接收侧开启后看一下 `/GFBsMain gmaplua status`，等客户端应用完成再试。后来进场的玩家会执行入口的初始化，之前的消息不会再发一次。需要迟到玩家看到某个世界状态时，可以用服务端原生设备接口维护状态，客户端事件主要用来补临时画面和提示。

| 事件名 | 运行侧 | 回调参数 |
| --- | --- | --- |
| `player.join` | 服务端 | `uuid, name` |
| `player.leave` | 服务端 | `uuid` |
| `player.dimension` | 服务端 | `uuid, dimension`，维度是到达侧 |
| `block.break` | 服务端 | `x, y, z, dimension, uuid`，对应玩家破坏方块事件 |
| `world.unload` | 服务端 | `dimension`，维度正在卸载 |
| `world.fillDone` | 服务端 | `jobId, changed, volume`，全工程可监听，按 ID 筛选自己的任务 |
| `ccio.message` | 服务端 | `computerId, topic, ...`，来自通过 GFBS CC:I/O 桥执行 `gmap.send` 的电脑。 |
| `cct.message` | 服务端 | `computerId, dimension, x, y, z, topic, ...`，来自直接调用 `gfbsMap.send` 的电脑。 |
| `file.change` | 两侧 | `path`，虚拟资源更新。 |
| `file.result` | 客户端 | `request, path, ok, error`，客户端写入的确认结果。 |
| `morphe.action` | 服务端 | `player, session, document, action, payloadSnbt`，来自 Morphe 远程会话。 |
| `morphe.widget` | 客户端 | `subscription, event, widget, data`，来自已订阅的本地控件事件。 |
| `auralis.sound` | 客户端 | `handle, event`，来自开启了事件的本地声音。 |
| `gltf.animation` | 客户端 | `model, layer, clip, event, seconds`，来自已设置的动画标记。 |
| `dmr_startup_*`、DMR 融毁事件 | 服务端 | 时间线多数节点无参数，见下方列表。 |
| `IO.Clients.emit` 的自定义名称 | 客户端 | `...` 是原样发送的参数，无附加的事件名参数。 |

事件名区分大小写，最多 `128` 个 UTF-16 代码单元。网络消息支持 `nil`、布尔值、有限数值和短字符串。每个字符串最多 `256` 个 UTF-16 代码单元。`IO.Clients.emit` 可带最多 `16` 个值，走旧桥接器时，`IO.CCT.Comp.sendViaBridge` 的 `topic` 加后续数据合计最多 `16` 个值。电脑发出的 `gmap.send` 在话题之后最多带 `14` 个值，因为地图回调还要收到电脑 ID 和话题。这两种旧消息要把表拆成字段。入口调用与 CC 直连可以传有界嵌套表。

#### 实作服务端触发、客户端表现

挑一个测试用方块，把坐标记下来。先新建客户端脚本 `tutorial/signal-client.lua`，写入下面的代码并启用。在输出看见 `入口效果已就绪` 后再启用发送端。

```lua
local generation = 0

IO.Events.on("tutorial.entry_pulse", function(contrast, holdTicks)
    generation += 1
    local current = generation
    IO.Adjust.set("contrast", contrast)
    print("收到入口信号", contrast)
    task.wait(holdTicks)
    if current == generation then
        IO.Adjust.clear("contrast")
    end
end)

print("入口效果已就绪")
```

再新建服务端脚本 `tutorial/signal-server.lua`，把 `target` 换成测试方块的坐标。启用后回到游戏，拆掉该方块。客户端会提高两秒对比度，重新打开 IDE 能看到 `收到入口信号 20`。服务端日志记录信号发往了几个客户端。要再触发，放回方块重新拆一次。`generation` 让上一轮延时结束时不会提前清掉新一轮的效果。

```lua
local target = {x = 0, y = 64, z = 0}

IO.Events.on("block.break", function(x, y, z, dimension, uuid)
    if dimension ~= "minecraft:overworld" then
        return
    end
    if x == target.x and y == target.y and z == target.z then
        local sent = IO.Clients.emit("tutorial.entry_pulse", 20, 40)
        print("已发往客户端", sent, "触发者", uuid)
    end
end)
```

要接入真实的设施演出，可把服务端回调换到 `dmr_meltdown_start` 等时间线节点，按演出所需调用设备或发送同样的客户端消息。GF-LUA 监听 DMR 时直接 `IO.Events.on` 对应的名字即可。

#### DMR 时间线事件名

点火演出的九个事件都无额外参数。按时间线顺序如下。

| 节点 | 事件名 |
| --- | --- |
| 点火演出开始 | `dmr_startup_start` |
| 启动点火程序的播报 | `dmr_startup_ignition_started` |
| 启动音乐发起播放 | `dmr_startup_music_start` |
| 开始抬升核心上层结构 | `dmr_startup_upper_structure_raising` |
| 上层结构到达工作位置的播报 | `dmr_startup_upper_structure_raised` |
| 激活催化剂的播报 | `dmr_startup_catalyst_activation` |
| 发起初始供能音频 | `dmr_startup_initpower` |
| 催化剂上线的播报 | `dmr_startup_catalyst_online` |
| 反应堆上线的播报 | `dmr_startup_reactor_online` |

点火事件跟随服务端时间线，到达节点时触发。下表是融毁分支中可用的事件 ID。不同流程只会走到各自的节点，先启用监听再开演出。

| 环节 | 事件名 |
| --- | --- |
| 启动、内爆、闪烁 | `dmr_meltdown_start`、`dmr_implosion`、`dmr_implosion_2`、`dmr_implosion_3`、`dmr_flash_loop_start` |
| 红码、倒计时和停机窗口 | `dmr_redcode_announced`、`dmr_countdown_start`、`dmr_shutdown_window_open`、`dmr_hex_cracker_triggered`、`dmr_countdown_end` |
| 后续演出 | `dmr_p2_start`、`FAC_OMNI`、`dmr_shelter_gate_opened`、`dmr_lockdown_initiated`、`dmr_gravity_source_detected` |
| 结局 | `dmr_explosion_start`、`dmr_explosion_main`、`dmr_facility_restore`、`dmr_shutdown_success`、`dmr_shutdown_failure`、`dmr_meltdown_end` |

`dmr_shutdown_window_open` 的回调可收一个停机码。其余上表节点按各自演出流程触发，写演出脚本时，先按无参数回调处理即可。`FAC_OMNI` 要保留大写。

### CC:Tweaked 电脑直连与外设控制

这版可以在服务端按 CC 电脑 ID 或运行实例 UUID 发消息，普通电脑、海龟和掌上电脑都用同一套接口。数字 ID 重复时，改用 `list` 或 `at` 返回的 `instance`。运行实例 UUID 只用于精确找到当前实例。

| 调用 | 返回值与用法 |
| --- | --- |
| `IO.CCT.Comp.list(dimension?, offset?, limit?)`、`IO.CCT.Comp.get(computer)` | 分页查运行实例，或用电脑 ID、实例 UUID 查一台。 |
| `IO.CCT.Comp.at(x, y, z, dimension?)` | 按位置查已加载的电脑方块，也能读到尚未启动的方块。 |
| `IO.CCT.Comp.send(computer, topic, ...)`、`IO.CCT.Comp.queueEvent(computer, event, ...)` | 排入 `gfbs_script` 或指定名称的 CC 事件，返回是否投递。 |
| `IO.CCT.Comp.setPower(computer, action)`、`IO.CCT.Comp.setPowerAt(x, y, z, action, dimension?)` | 控制开机、关机、重启。动作用 `on`、`off`、`reboot`。 |
| `IO.CCT.Periph.get(x, y, z, face, dimension?)` | 使用 CC 原生查找规则，返回外设的 `type`、`types` 和 `methods`。 |
| `IO.CCT.Periph.call(x, y, z, face, method, dimension?, ...)` | 在坐标上直接调用外设方法，可接收原生多返回值。 |
| `IO.CCT.Periph.getAttached(computer, side)`、`IO.CCT.Periph.callAttached(computer, side, method, ...)` | 查找、调用挂在指定电脑本地侧的外设，比如 `left` 或 `back`。 |
| `IO.CCT.Periph.listWired(x, y, z, face, dimension?)` | 返回指定位置有线调制解调器看到的外设名称。 |
| `IO.CCT.Periph.getWired(x, y, z, face, name, dimension?)`、`IO.CCT.Periph.callWired(x, y, z, face, name, method, dimension?, ...)` | 用有线网络里的名称找外设、调用原生方法。 |

#### 实作一台直连电脑的回执

先启用下面的 GMAP-LUA 服务端脚本。它从收到的坐标查找电脑，用实例 UUID 回信。围绕电脑通信可以传字符串、布尔、有限数值、空值及有界嵌套表。

```lua
IO.Events.on("cct.message", function(id, dimension, x, y, z, topic, data)
    if topic ~= "tutorial.ping" or type(data) ~= "table" then
        return
    end
    local computer = IO.CCT.Comp.at(x, y, z, dimension)
    local address = if computer and computer.instance then computer.instance else id
    print("直连回执", IO.CCT.Comp.send(address, "tutorial.pong", {received = data.text}))
end)
```

在一台已开机的 CC:Tweaked 电脑上运行下面的程序。收到响应会显示 `维护终端`。这段程序用 CC 电脑自带的 Lua 环境，`gfbsMap.send` 由 GFBS : Main 加入。

```lua
local accepted = false
for attempt = 1, 10 do
    if gfbsMap.send("tutorial.ping", {text = "维护终端"}) then
        accepted = true
        break
    end
    sleep(0.1)
end
assert(accepted, "请检查地图脚本是否已启用并订阅 cct.message")

local timer = os.startTimer(3)
while true do
    local event, first, second = os.pullEvent()
    if event == "gfbs_script" and first == "tutorial.pong" then
        print(second.received)
        break
    end
    if event == "timer" and first == timer then
        error("没有收到地图脚本的回执")
    end
end
```

`gfbsMap.send` 返回 `true` 时，这条消息已进入所有当前订阅脚本的队列，处理结果等上面的 `tutorial.pong` 回执。返回 `false` 时，这条消息没有投给任何订阅者。可能是脚本还没启动、没有监听器、达到发送限额，或者事件队列已经满了。像例子一样等一小会儿再重试被拒收的消息，给重试留个上限。频繁更新同一设备时，可以合并中间状态再发。

#### 实作一块无需接电脑的彩色屏幕

在主世界放一块高级监视器。把坐标改成其中一块方块的坐标，在附近运行下面的服务端脚本。屏幕会清空，第一行显示不同颜色的 `GFBS`，输出可以看到屏幕宽高。

```lua
local x, y, z = 0, 64, 0 -- 高级监视器坐标
local periph = IO.CCT.Periph
assert(periph.get(x, y, z, "north"), "这一面找不到外设")
local function screen(method, ...)
    return periph.call(x, y, z, "north", method, nil, ...)
end

screen("setTextScale", 0.5)
screen("clear")
screen("setCursorPos", 1, 1)
screen("blit", "GFBS", "0123", "ffff")
local width, height = screen("getSize")
print("屏幕大小", width, height)
```

`call` 和 `callWired` 的可变参数跟在维度后面。示例里的 `nil` 让维度沿用主世界。坐标直连使用世界方向，电脑挂接接口使用 CC 本地侧。需要实际挂载文件系统、依赖外设挂接身份或等待 CC 协程的原生方法，仍要在 CC 电脑内调用。

#### 实作一个能继续调用的 GPU 对象

上面的监视器方法返回屏幕宽高。Tom’s Peripherals 的 GPU 还能返回图像、图像的绘图接口和 GPU3D 对象。拿到对象后，用点号调用它的方法，例如 `image.getWidth()`。

在主世界放一个 [Tom’s Peripherals GPU](https://modrinth.com/mod/toms-peripherals/version/cVKrrVdt)。把下面的坐标换成 GPU 方块的位置，再启用这段服务端脚本。例子先在一张 16×16 的内存图像里写一个像素，输出图像宽高和读回的像素值，再往同一张图像画三角形。

```lua
local x, y, z = 0, 64, 0 -- GPU 方块坐标
local periph = IO.CCT.Periph
local image = periph.call(x, y, z, "north", "newImage", nil, 16, 16)
image.setRGB(0, 0, 0xFF123456)
print("图像大小", image.getWidth(), image.getHeight(), "像素", image.getRGB(0, 0))

local canvas = image.gpuDraw()
local gl = canvas.createWindow3D(0, 0, 16, 16)
gl.glLoadIdentity()
gl.glFrustum(60, 0.1, 100)
gl.clear()
gl.glBegin(4) -- GL_TRIANGLES
gl.glColor(0xFFFFFFFF)
gl.glVertex(-0.4, -0.4, -2)
gl.glVertex(0.4, -0.4, -2)
gl.glVertex(0, 0.4, -2)
gl.glEnd()
gl.render()
gl.sync()
```

`call`、`callAttached` 和 `callWired` 都可以接收这类对象。外设直接返回函数时也可以照常调用，表里的对象和函数同样可用。拿到的对象留在当前脚本里使用，给 `IO.Scripts`、`task.parallel` 或 CC 消息传坐标、数字、字符串等普通数据。拆掉外设、断开连接或重启脚本后，要重新取得对象。GPU3D 的其他方法可查 [Tom’s Peripherals GPU3D 文档](https://github.com/tom5454/Toms-Peripherals/wiki/GPU3D)。

#### 实作旧桥接器的电脑回执

在**主世界**把 GFBS CC:I/O 桥接器连到有 CC:Tweaked 的电脑，记录桥接器方块坐标。先启用下方的 GMAP-LUA 服务端脚本，修改 `bridge` 里的三个坐标。

```lua
local bridge = {x = 0, y = 64, z = 0}

IO.Events.on("ccio.message", function(computer, topic, text)
    if topic ~= "tutorial.ping" or type(text) ~= "string" then
        return
    end
    local reply = "收到 " .. string.sub(text, 1, 240)
    local sent = IO.CCT.Comp.sendViaBridge(bridge.x, bridge.y, bridge.z, computer, "tutorial.pong", reply)
    print("已向电脑回复", computer, sent)
end)
```

接下来这段应写进 **CC:Tweaked 电脑**，可以在电脑终端用 `edit map_ping` 新建，然后运行 `map_ping`。`peripheral` 和等待电脑事件的 `os.pullEvent` 都是由 CC:Tweaked 提供的。

```lua
local gfbs = assert(peripheral.find("gfbs"), "请接上 GFBS CC:I/O 桥接器")
assert(gfbs.invokeApi("gmap.send", "tutorial.ping", "维护终端"), "地图脚本没有接收消息")

local timer = os.startTimer(3)
while true do
    local event, arg1, arg2 = os.pullEvent()
    if event == "gfbs_script" and arg1 == "tutorial.pong" then
        print(arg2) -- 收到 维护终端
        break
    end
    if event == "timer" and arg1 == timer then
        error("没有收到地图脚本的回执")
    end
end
```

和 `gfbsMap.send` 一样，`gmap.send` 的布尔返回值表示是否成功入队。这条回执走 `gfbs_script`，电脑收到的第一个附带值是 `topic`。CC:I/O 电脑直接订阅 DMR 等设备事件时用的是 `gfbs_event`，第一个附带值是事件 ID。写桥接脚本时，可以给自己用的话题加上设施或模块前缀，避免同一张地图上几台电脑把消息串到一起。

## GFBS 系列模组

输入 `IO.Auralis.`、`IO.Morphe.` 或 `IO.Gltf.` 触发补全，可以看到当前运行侧的接口。客户端入口管理自己的声音、窗口和模型，服务端入口可以向指定玩家开启会话或发布同步操作。脚本停止时会释放它持有的临时实例。

### GFBS-Auralis

| 接口 | 运行侧 | 用法 |
| --- | --- | --- |
| `IO.Auralis.Sound.create(sound, streamed?, autoplay?, events?)`、`IO.Auralis.Sound.get(handle)` | 客户端 | 异步创建声音，返回句柄。用 `get` 查 `loading`、`ready, info` 或 `error, message`。开启事件时可监听 `auralis.sound`。 |
| `IO.Auralis.Sound.control`、`remove`、`set`、`setPosition`、`tween` | 客户端 | 播放、暂停、继续、停止和释放。可设置音量、音高、速度、循环、衰减、优先级和总线，部分数值属性可补间。 |
| `IO.Auralis.Bus`、`IO.Auralis.Effect` | 客户端 | 查找、创建和设置本地总线。发现原生效果类型，将效果插入总线、挂接、调序并修改参数。 |
| `IO.Auralis.Remote.play(players, sound, options?)` | 服务端 | 向指定玩家播放注册声音，返回远程句柄。可传玩家名、UUID 或至多 32 名玩家的列表。 |
| `IO.Auralis.Remote`、`IO.Auralis.Remote.Bus` | 服务端 | 用句柄暂停、停止、调节声音、补间或绑定到实体和方块。也可以管理指定玩家的总线。 |

把下面这段放进客户端脚本。加载完成后会播放一次音符盒的提示音。打开「输出」可查看 Auralis 的原生事件。

```lua
local sound = IO.Auralis.Sound
local handle = sound.create("minecraft:block.note_block.pling", false, false, true)
IO.Events.on("auralis.sound", function(source, event)
    if source == handle then
        print("声音事件", event)
    end
end)

local status, info = sound.get(handle)
while status == "loading" do
    task.wait(1)
    status, info = sound.get(handle)
end
assert(status == "ready", info)
sound.set(handle, "volume", 0.5)
sound.set(handle, "static", true)
sound.control(handle, "play")
```

要只给某个玩家播放设施广播，服务端可用 `IO.Auralis.Remote.play(player, sound, {volume = 0.5, static = true})`。让玩家沿设备位置听到声源时，可用 `bindBlock(handle, x, y, z, dimension?)` 或 `bindEntity(handle, uuid, dimension?)`。

### GFBS-Morphe

| 接口 | 运行侧 | 用法 |
| --- | --- | --- |
| `IO.Morphe.version()`、`IO.Morphe.list(kind)` | 两侧 | 查询模组和脚本 API 版本，列出 `widgets`、`effects`、`modules` 或 `extensions`。 |
| `IO.Morphe.open(document, dataSnbt?, options?)`、`getScreen`、`reload`、`close` | 客户端 | 打开、检查、重载和关闭脚本创建的本地屏幕。 |
| `IO.Morphe.Hud.show(layer, document, dataSnbt?, options?)`、`hide`、`setInteractive` | 客户端 | 显示、隐藏 HUD 层和切换交互状态。 |
| `IO.Morphe.Widget` | 客户端 | 在本入口打开的屏幕中查询、创建、移除、改属性，设置动画和效果。用 `watch(widget, event)` 和 `unwatch(subscription)` 管理监听。 |
| `IO.Morphe.Remote.open(player, document, dataSnbt?)`、`showHud(player, layer, document, dataSnbt?, options?)`、`close(session)` | 服务端 | 开关指定玩家的屏幕或 HUD 会话，可传入初始 SNBT 数据。 |

#### 实作一个五秒钟的状态 HUD

Morphe 界面文档使用资源 ID。准备一个启用的客户端资源包，在包里新建 `assets/tutorial/ui/status.lua`，填入下面的 Morphe 脚本。如果从空文件夹开始建资源包，把 `{"pack":{"pack_format":15,"description":"GMAP-LUA 练习资源"}}` 保存为包根目录的 `pack.mcmeta`。将资源包放进游戏实例的 `resourcepacks`，在游戏设置里启用。

```lua
ui.mount(ui.text({
    id = "status",
    text = "控制室在线",
    width = 140,
    height = 20
}))
```

再把下面一段建成 GMAP-LUA 客户端入口。启用后按 `F9` 回到游戏，应该能看到测试层显示的文字，五秒后会自动关闭。

```lua
local hud = IO.Morphe.Hud
local layer = hud.show("tutorial:status", "tutorial:ui/status.lua")
task.wait(100)
hud.hide(layer)
```

设施控制台要让服务端处理某次点击时，可用 `IO.Morphe.Remote.open` 或 `showHud` 发会话。在 Morphe 文档里用 `ui.action` 发送动作，在服务端地图脚本里监听 `morphe.action(player, session, document, action, payloadSnbt)`，根据实际会话和动作执行对应操作。只改本地界面上的临时值时，可用 `IO.Morphe.Widget.set`。

### GFBS-glTF

| 接口 | 运行侧 | 用法 |
| --- | --- | --- |
| `IO.Gltf.Model.load(asset)`、`get`、`place`、`remove` | 客户端 | 异步加载 glTF、GLB 或 OBJ 资源，取得概要，在 GFBS-RP 世界渲染中放置，最后释放。 |
| `IO.Gltf.Model.setRender`、`setCollision`、`clip` | 客户端 | 修改显示、场景、光照等属性，或为模型建立本地碰撞形状并做射线查询。 |
| `IO.Gltf.Node`、`IO.Gltf.Primitive` | 客户端 | 控制节点变换、可见性、颜色、光照和形变权重。可覆盖图元材质的基础颜色、金属度、粗糙度、自发光、透明度等。 |
| `IO.Gltf.Animation` | 客户端 | 播放动画，管理多层混合、节点掩码、时间位置、暂停、续播和变速。动画标记可触发 `gltf.animation`。 |
| `IO.Gltf.Remote.play(kind, target, clip, speed?, loop?, transition?, dimension?)`、`control(kind, target, action, dimension?)` | 服务端 | 向已加载实体、方块实体或自定义资源 ID 同步原生动画。客户端模型可以用 `IO.Gltf.Animation.bind` 绑定自定义目标 ID。 |

客户端脚本可以加载模组随附的测试模型。把位置改成你附近的一块空地，运行后在输出看模型的节点数。十秒后脚本释放模型。

```lua
local modelApi = IO.Gltf.Model
local model = modelApi.load("gfbs_main:models/block/test_model.glb")
local status, info = modelApi.get(model)
while status == "loading" do
    task.wait(1)
    status, info = modelApi.get(model)
end
assert(status == "ready", info)
modelApi.place(model, 0.5, 65, 0.5, 0, 1) -- 改成附近的空位
print("模型节点数", info.nodes)
task.wait(200)
modelApi.remove(model)
```

选节点时可用唯一名称、路径或原生零基索引，图元索引也从 0 开始。模型碰撞用于客户端射线查询。影响玩家行走或物理的世界碰撞仍由服务端控制。

更细的签名可直接看 IDE 提示。项目文档也保留了各接口的运行方式。[GMAP-LUA 项目文档](GMAP-LUA.md)

## 排错

| 现象 | 先查什么 |
| --- | --- |
| `F9` 没反应 | 关闭聊天或其他界面，确认在游戏按键设置里「切换 GMAP-LUA IDE」未冲突。试 `/GFBsMain gmaplua edit`，检查服务端版本与 OP3 权限。 |
| `Ctrl+S` 后没输出 | 看文件的启用状态、输出过滤条件和运行侧。新文件先右击「启用并实行」，只挂监听的脚本还要触发对应事件。 |
| 「问题」为空，运行仍报错 | 看「输出」的错误堆栈。语法通过后，宿主仍会检查实际参数、区块、设备或玩家是否可用。未处理的异常会停止该脚本，改好源码再保存或重启。 |
| 找不到模块、模块已禁用 | 检查虚拟路径全名、扩展名、模块类型和启用状态。先启用被依赖模块再启用入口。 |
| `attempt to call nil` 或表访问错误 | 核对拼写、`local` 作用域及运行侧。服务端函数写到客户端，或把原生接口调用挪进 `task.parallel`，对应全局值可能是 `nil`。 |
| `Position is outside the loaded world` | 核对世界边界、坐标和维度，走近目标加载区块后再重试。服务端缺省维度为主世界。 |
| 心跳或帧回调少于预期 | 检查 TPS、FPS 及回调是否挂起。调度紧张时会合并时钟样本，可按 `deltaSeconds` 推进状态。 |
| `RunService.PreRender` 或 `RunService.GTick` 为 `nil` | 检查文件类型。`PreRender` 在客户端脚本使用，`GTick` 在服务端脚本使用。 |
| `Class Hook source is unavailable on this side` | 在当前运行侧先执行 `IO.ClassHook.list()`。复制目录里的完整类名，并保留大小写和内部类名中的 `$`。 |
| Class Hook 已订阅，输出仍为空 | 先启用入口，再触发事件。区块 Hook 要等新的加载或卸载。Lamp 电网 Hook 可在练习世界里用一次短闪验证。 |
| `IO.World.Lamp.get` 返回 `nil` | 核对整数坐标、当前维度和区块是否已加载。整片电网状态用 `IO.World.Lamp.getGrid()`。 |
| `Host operation budget exhausted for this tick` | 把工作拆到多个 tick。小批量循环可用 `task.wait(1)`，大区域写入用 `IO.World.fill`。 |
| `Script export is unavailable` | 检查完整入口路径、目标是否启用并已导出，以及 `local`、`server`、`operator`、`public` 的范围。服务端调客户端时，目标玩家要在线且已应用运行包。 |
| JSON 能读但不能保存 | 确认路径以 `.json` 结尾、模板模式允许脚本写入，再看内容大小和格式。客户端写入先看 `IO.Files.result` 的确认。 |
| 玩家设置读到了默认值 | 在 IDE 的「客户端实例」检查 UUID 和路径。每个玩家的覆写独立。使用「重置」后会回到模板。 |
| 红石 `setOutput` 报错 | 检查是否已经放好标靶、拉杆或 CC 红石中继器，并按块类型使用强度和面参数。有归零计划的标靶要等脉冲结束。 |
| `gfbsMap.send` 或 `gmap.send` 返回 `false` | 看地图脚本是否已启用，并且执行到 `cct.message` 或 `ccio.message` 的订阅。发送太快时先减小频率，再重试被拒收的消息。 |
| 之前拿到的 CC 对象用不了了 | 确认来源外设仍然加载且保持连接。外设更换、线路重新接通或脚本重启后，重新调用外设取得对象。 |
| CC 外设方法找不到或不可调用 | 用 `IO.CCT.Periph.get` 看实际的类型和方法名单。检查世界方向、区块，或改用适当的电脑挂接、有线网络接口。需要 CC 协程的方法放回电脑程序里执行。 |
| 音效没有播、模型没有出现 | 先查句柄状态是否 `ready`，再核对资源 ID、当前运行侧和最终播放或放置调用。 |
| 客户端没有收到 `IO.Clients.emit` | 确认客户端已应用当前修订，回调的事件名完全一致，并在发送前启用了监听。观察发送端返回的数量和两侧日志。 |
| 暂停后看不到刚改的代码 | 调试的是发布版。先 `Ctrl+S`，再用「重跑」确认断点的位置。 |
| 重连后临时状态从头开始 | 脚本入口会初始化新实例。要随世界保存的状态用对应的原生持久化入口，临时画面则在初始化或收到新事件后重建。 |
