# GMAP-LUA 地图脚本教程

适用版本 **GFBS : Main 2AlpBv.1042 (更高版本可能部分适用)** · Minecraft 1.20.1 Forge

GMAP-LUA 是世界存档里的脚本工程，也是按 `F9` 打开的游戏内 IDE。GF-LUA 是在里面写的语言，语法从 Luau 衍生。做一张设施地图时，可以让服务端脚本管门、灯和流程，让客户端脚本管各玩家看到的临时效果，再把两边都要用的配置放到模块里。

> 如需更深层了解 GF-LUA，请查看 [GF-LUA相关源码](https://github.com/LytharaLab/GFBS-Main/releases/download/alpbv1042/GFLUAVM-SRC-AlpBv1042.zip)
---

- [入门](#入门) · 安装、建文件、运行第一段脚本
- [基础](#基础) · 从变量、循环和表写到函数与类型标注
- [进阶](#进阶) · 模块、事件、任务、断点和多人协作
- [原生 API](#原生-api) · 按运行侧查签名、返回值和实作示例
- [排错](#排错) · 脚本没跑、按键没反应、为什么原生调用报错

## 入门

### 进游戏之前

用 **Java 17** 启动 Minecraft **1.20.1**。下面这组版本与 1042 的构建配置一致。把模组 JAR 放进对应 Forge 实例的 `mods` 文件夹。联机时，客户端和服务端都装这组必需模组。

| 组件 | 版本 |
| --- | --- |
| Forge | `47.4.21` |
| GFBS : Main | `gfbs_main-2.0-alpbv.1042.jar` |
| GFBS-Auralis | `2.3.2` |
| GFBS-Morphe | `1.0.1` |
| GFBS-glTF | `1.6.2` |
| CC:Tweaked | `1.120.2`，Minecraft 1.20.1 Forge 版 |

下载入口在 [1042 发布页](https://github.com/LytharaLab/GFBS-Main/releases/tag/alpbv1042)、[GFBS-Auralis](https://github.com/LytharaLab/GFBS-Auralis/releases)、[GFBS-Morphe](https://github.com/LytharaLab/GFBS-Morphe/releases)、[GFBS-glTF](https://github.com/LytharaLab/GFBS-glTF/releases) 和 [CC:Tweaked](https://modrinth.com/mod/cc-tweaked/versions?g=1.20.1&l=forge)。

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

`print` 会写日志。服务端的消息会实时送给正打开 IDE 的编辑者，收起 IDE 后触发的服务端脚本可以去服务端 `logs/latest.log` 查。单人世界看当前游戏实例的日志。这个脚本只有一句，入口执行完就会等着。右击「禁用并停止」以后，进出世界也不会再执行它。

再在同一个文件夹建 `tutorial/hello-client.lua`，类型选「客户端脚本」。贴入代码，右击「启用并实行」。这次到输出面板切换「客户端」筛选。

```lua
print("我在", World.dimension(), "当前日时间", World.getTime())
```

在主世界，维度会显示 `minecraft:overworld`。同一条服务端入口在服务器上运行一份，客户端入口在装有相应运行时的玩家电脑上各运行一份。后加入的玩家也会加载已启用的客户端脚本。切换客户端关卡时，脚本会在新关卡重新初始化。

### 认一下窗口

![alpbv1042 发布页中的 GMAP-LUA IDE 截图](https://github.com/user-attachments/assets/90025e6d-2ad7-4068-94fe-beed8f768127)

左边是「资源管理器」。点目录名前的箭头折叠，点脚本切换标签。上方可以建文件、移动、删除、刷新、保存和重启。同一个脚本的草稿、滚动位置和撤销记录留在自己的标签页。底部 `▤` 按钮可以展开输出等面板，空间小就拖一拖面板的上缘。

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

工具栏的「重启」也有三种范围。要重启其中一个入口，用右键菜单里的「重启脚本」。`Ctrl+S` 成功后工程会随世界正常保存。备份地图时一起保留存档下的 `data/gfbs_gmaplua.dat`，里面是整份工程。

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

用 `:` 可以把对象本身作为第一个参数传给方法。`door:setOpen(true)` 等同于 `door.setOpen(door, true)`。GFBS 的现成接口一般在表上直接用 `.`，比如 `Lamp.setPower(true)`。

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
| `task` | `spawn`、`wait`、`parallel`、`await` |

`string.sub` 的位置从 1 开始，包含结束位置，负数从末尾算起。`string.find` 做字面搜索，返回开始和结束位置，找不到时返回 `nil`。本版的字符串长度和索引按 UTF-16 代码单元算。一般汉字占一个位置，`😀` 这样的字符占两个。`table.concat` 适合拼连续的字符串或数字列表。

```lua
local first, last = string.find("D-01 / D-02", "D-02")
print(first, last, string.sub("D-01 / D-02", first, last)) -- 8 11 D-02
print(string.len("机房"), #"😀")                         -- 2 2
print(table.concat({"入口", "机房", "出口"}, " / "))
```

从 Roblox 或其他 Lua 宿主移植脚本时，先用这里的库和游戏内补全核对。`game`、`Instance`、`io`、`os` 在 GMAP-LUA 的环境里默认为 `nil`。`print`、`Events` 和下一节的游戏 API 由 GMAP-LUA 的运行侧提供。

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

### 用事件驱动脚本

入口执行到末尾以后，已经登记的监听器继续生效。`Events.on(事件名, 函数)` 返回监听 ID。同一个函数可以订阅多个事件，`Events.off(id)` 只撤掉对应的一项。GMAP-LUA 会在之后的调度中执行回调，所以需要在事件发生前启用脚本。

下面是服务端的 `tutorial/first-break.lua`。启用后按 `F9` 回游戏，在练习场拆两个方块。服务端 `logs/latest.log` 只会记录第一个方块的坐标，随后监听器自行解除。

```lua
local subscription
subscription = Events.on("block.break", function(x, y, z, dimension)
    if subscription == nil then
        return
    end
    Events.off(subscription)
    subscription = nil
    print("第一个破坏坐标", x, y, z, dimension)
end)
```

回调捕获了外层的 `subscription`。这种能记住外层局部变量的函数叫闭包。写成先声明、再赋值，回调就能取到正确的 ID。解除监听后把它设为 `nil`，同一 tick 已经排队的回调也会跳过。地图脚本里可以用同样的办法记当前关卡阶段、门的目标状态或等待处理的任务句柄。重启入口会重新初始化这些值。

### 计时、协程和并行

`task.spawn(fn, ...)` 将一个函数排进本侧调度队列。它适合在游戏线程分步骤做事，可以调用本侧的游戏 API。`task.wait(n)` 暂停当前任务，其他任务仍可推进。无参数时等一 tick，`n` 允许 `0` 到 `72000`，实际至少等一 tick。游戏正常跑 20 TPS 时，`20` tick 约一秒。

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

| 配置项 | 默认值 | 作用 |
| --- | --- | --- |
| `server.gfbs.gmaplua.enabled` | 开 | 控制地图脚本运行和发布，关闭时仍可打开工程。 |
| `server.gfbs.gmaplua.jit` | 开 | 服务端热编译。切换会重建运行时。 |
| `server.gfbs.gmaplua.tick_us` | `1500` | 服务端 GF-LUA 每 tick 共享预算，范围 `200–5000` 微秒。 |
| 客户端设置 `gmaplua.jit` | 开 | 当前客户端的热编译开关。 |
| 客户端设置 `gmaplua.tick_us` | `1200` | 当前客户端每 tick 共享预算，范围 `150–4000` 微秒。 |

## 原生 API

下面的签名中，`?` 表示该参数可省略，`...` 表示可再传多个值。服务端的 `dimension` 省略时取 **主世界**。要操作玩家所在维度，使用事件拿到的维度 ID，或明确传 `minecraft:the_nether` 等完整 ID。客户端读的是当前关卡。只要接口里有 `player`，就填在线玩家的游戏内账号名或 UUID 字符串。`uuid` 则是实体 UUID。

API 的三种失败情况要分开看。`false` 通常是操作没生效，`nil` 可以代表没有结果，参数错误或目标不可用则可能抛异常。每个函数的约定在表里注明。IDE 里输入 `World.` 再按 `Ctrl+Space`，可以随时查当前侧的参数提示。

### 世界与命令

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `World.getBlock(x, y, z, dimension?)` | 两侧 | 方块注册 ID，如 `minecraft:stone`。服务端要求坐标为整数且区块已加载。客户端会向下取整，越界或区块未加载时为 `nil`，指定维度时须等于当前维度。 |
| `World.setBlock(x, y, z, block, dimension?)` | 服务端 | `boolean`。用方块 ID 的默认状态放置，`minecraft:air` 可清空。 |
| `World.setBlockProperty(x, y, z, property, value, dimension?)` | 服务端 | `boolean`。修改现有方块状态。属性名与属性值都传字符串，比如 `"lit", "true"` 或 `"facing", "north"`。 |
| `World.fill(x1, y1, z1, x2, y2, z2, block, dimension?)` | 服务端 | 任务 ID 字符串。两角都计入，最多 `32768` 格，分 tick 执行。两端坐标须有效并已加载，处理中遇到不可写的位置会跳过。监听 `world.fillDone` 取结果。 |
| `World.getTime(dimension?)` | 两侧 | 数字，世界日时间，单位 tick。客户端直接写 `World.getTime()`。 |
| `World.setTime(ticks, dimension?)` | 服务端 | `true`。设置日时间，使用非负整数。`0` 对应一天开始，`6000` 对应正午。 |
| `World.setWeather(weather, durationTicks, dimension?)` | 服务端 | `true`。天气填 `clear`、`rain` 或 `thunder`，持续 `1–720000` tick。 |
| `World.dimension()` | 客户端 | 当前维度 ID 字符串。 |
| `GameRules.get(name)` | 服务端 | 当前规则值，常见为布尔值或数字，其余已注册类型返回序列化的字符串。未知规则会报错。 |
| `GameRules.set(name, value)` | 服务端 | `true`。布尔规则传 `true`/`false`，整数规则通常允许 `0–4096`，`randomTickSpeed` 只允许 `0–32`。命令执行与管理相关规则受保护。 |
| `Commands.run(command, dimension?)` | 服务端 | 数字，命令执行结果。允许有一个开头的 `/`，用脚本的 OP3 身份在指定维度执行。 |

`Commands.run` 的准许列表是 `say`、`time`、`weather`、`difficulty`、`gamemode`、`effect`、`title`、`playsound`、`stopsound`。执行链或重定向、服务端管理命令和其他根命令会被拒绝。地图方块变动走 `World`，规则变动走 `GameRules`。这些入口会检查边界、注册 ID 和受到保护的内容。

比如要验证服务端入口，既能在输出里看数值，也能让它往游戏聊天发一条消息。下面的三行建成服务端脚本即可。

```lua
print("当前日时间", World.getTime())
print("昼夜是否推进", GameRules.get("doDaylightCycle"))
Commands.run("say GMAP-LUA 世界接口测试完成")
```

#### 实作一小段彩色地砖

找一块空地，按 `F3` 抄下你脚下一排三个可替换方块的起点坐标。把下面的 `0, 64, 0` 换成这组坐标，在附近启用 `tutorial/fill.lua`，类型选服务端脚本。

```lua
local x, y, z = 0, 64, 0
local dimension = "minecraft:overworld"
local pendingId
local listener

listener = Events.on("world.fillDone", function(id, changed, volume)
    if id ~= pendingId then
        return
    end
    print("地砖已处理", changed, "/", volume)
    Events.off(listener)
end)

pendingId = World.fill(x, y, z, x + 2, y, z, "minecraft:yellow_concrete", dimension)
print("已排队", pendingId)
```

第一次正常改动三格时，输出 `地砖已处理 3 / 3`。重跑时地砖已经是目标方块，`changed` 可以是 `0`。`volume` 是任务请求的体积，`changed` 才是实际发生变动的格数。填充任务取消时已改过的格子会保留。要在地图中反复切换格子，可以把「恢复原状」也做成一个明确的方块变更步骤。

### 实体、物品和容器

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `Entity.spawn(entity, x, y, z, dimension?)` | 服务端 | UUID 字符串，未加入世界时为 `nil`。传实体类型 ID 和加载区块内的整数坐标。X、Z 放到方块中心。 |
| `Entity.remove(uuid, dimension?)` | 服务端 | `true`。移除该维度内已加载的非玩家实体。找不到会报错。 |
| `Entity.getPosition(uuid, dimension?)` | 服务端 | 三个数字 `x, y, z`。实体须已加载。 |
| `Entity.teleport(uuid, x, y, z, dimension?)` | 服务端 | `true`。目标可用小数，在实体所在维度内传送到有效且已加载的位置。 |
| `Entity.setVelocity(uuid, x, y, z, dimension?)` | 服务端 | `true`。三个速度分量各在 `-32–32`。 |
| `Item.spawn(item, count, x, y, z, dimension?)` | 服务端 | 掉落实体 UUID 字符串，未加入世界时为 `nil`。数量须在 `1` 到该物品的单堆上限。 |
| `Item.give(player, item, count)` | 服务端 | 实际放进背包的数量。空间不足时可能少于请求的数量。 |
| `BlockEntity.getType(x, y, z, dimension?)` | 服务端 | 方块实体类型 ID，无方块实体时为 `nil`。 |
| `BlockEntity.getItem(x, y, z, slot, dimension?)` | 服务端 | 两个值 `itemId, count`。空槽返回 `minecraft:air, 0`。 |
| `BlockEntity.setItem(x, y, z, slot, item, count, dimension?)` | 服务端 | `true`。覆盖一个有效槽位，会校验物品能否放进去和堆叠上限。清空槽位可传 `"minecraft:air", 0`。 |

建了实体以后，把 UUID 留在变量或表里，后面的更新、移动和清理都用这个 ID。下例把盔甲架放到主世界的测试点，打印实际位置，三秒后移除。提前停掉脚本时，记得从世界里清掉仍留着的盔甲架。

```lua
local x, y, z = 0, 65, 0 -- 换成附近留给盔甲架的空格
local stand = assert(Entity.spawn("minecraft:armor_stand", x, y, z), "未生成盔甲架")
local px, py, pz = Entity.getPosition(stand)
print("盔甲架位置", px, py, pz)
task.wait(60)
Entity.remove(stand)
```

方块实体接口要求区块已加载，读写物品还要求该方块实体是可识别的容器。槽位从 **1** 开始。做一个补货箱时，先在试验场放个空箱子，改好下面第一行坐标，贴到服务端脚本。输出应包含 `minecraft:paper 4`。

```lua
local x, y, z = 0, 64, 0 -- 换成主世界空箱子的坐标
assert(BlockEntity.getType(x, y, z) == "minecraft:chest", "这里需要放一个普通箱子")
BlockEntity.setItem(x, y, z, 1, "minecraft:paper", 4)
local item, count = BlockEntity.getItem(x, y, z, 1)
print("第一个格子", item, count)
```

### 设备、镜头、音频和倒计时

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `Lamp.flash(durationTicks, frequencyHz, dimension?)` | 服务端 | `true`。让指定维度的 GFBS 灯管闪烁。时长 `1–72000` tick，频率大于 `0`、最多 `60` Hz。 |
| `Lamp.setPower(enabled, dimension?)` | 服务端 | `true`。打开或关闭该维度的 GFBS 灯管电网，传布尔值。 |
| `Alarm.setActive(x, y, z, enabled, dimension?)` | 服务端 | `boolean`。设置该位置 GFBS Alarm 的开关。 |
| `Alarm.setColor(x, y, z, rgb, dimension?)` | 服务端 | `boolean`。颜色是 `0x000000–0xffffff` 的整数，例如 `0xff8040`。 |
| `Gate.setOpen(x, y, z, open, dimension?)` | 服务端 | `boolean`。让已注册的门开或关，设备不存在或不能执行时可能返回 `false`。 |
| `FDNN.emit(x, y, z, port, action, value, dimension?)` | 服务端 | 两个字符串 `status, message`。在设备的可发出端口发送信号。`port`、`action` 使用注册 ID，`value` 按端口定义的数据类型解析。 |
| `Camera.setFov(player, fov)` | 服务端 | `true`。设置该玩家的 FOV 调整值，范围 `-100–100`。`0` 恢复原倍率，`100` 约为两倍，`-100` 约为一半。 |
| `Camera.pulse(player, amplitude, speed, fadeIn, fadeOut)` | 服务端 | `true`。触发一次镜头震动。振幅 `0–4`，速度 `0–48`，淡入、淡出各 `0–30` 秒。 |
| `Exposure.set(player, exposure)` | 服务端 | `true`。立即设置该玩家的曝光 EV，并记录到玩家调色存档。`0` 是中性。 |
| `VirtualExposure.setAlpha(player, alpha)` | 服务端 | `true`。设置虚拟曝光遮罩强度，范围 `0–1`。 |
| `Music.play(player, cue)` | 服务端 | `true`。发出播放请求，使用已有的音乐注册 ID。 |
| `Notification.show(player, message)` | 服务端 | `true`。向一个在线玩家显示游戏内通知，正文最多 `256` 个 UTF-16 代码单元，显示约 `3.5` 秒。 |
| `Countdown.start(seconds)` | 服务端 | 倒计时句柄字符串。时长 `0.05–3600` 秒，全服共用一个设施倒计时，启动新的会替换旧的。 |
| `Countdown.stop(handle)` | 服务端 | `boolean`。停止由当前脚本启动且仍匹配句柄的倒计时。 |

设备接口需要真实方块和已加载区块。用 `/GFBsMain fdnn node x y z info` 可以在游戏内确认设备类型、启用状态和链接数。`FDNN.emit` 用你在设备端口上配好的发送端、动作和值。先在 IDE 里把返回的两项都打出来，`SUCCESS` / `ACCEPTED` 表示成功或已接受，`NO_ROUTE`、`OFFLINE`、`REJECTED`、`INVALID` 要结合 `message` 看。坐标找不到设备或端口不可用时，调用会直接报错。

下面是服务端的入场提示。每次有玩家登录时，用事件给出的 UUID 找目标，向该玩家发一条通知，再轻微震动镜头。启用时已经在线的玩家，下次加入时才会触发回调。

```lua
Events.on("player.join", function(uuid, name)
    Notification.show(uuid, "欢迎来到设施，" .. name)
    Camera.pulse(uuid, 0.15, 8, 0.1, 0.3)
end)
```

如果想让全服都看到同一块计时牌，用 `Countdown.start`。下面用服务端脚本起一个十秒的试验倒计时，三秒后用它自己的句柄停掉。设施已经在用全服倒计时的地图，另开练习世界试这段。

```lua
local handle = Countdown.start(10)
task.wait(60)
print("已停表", Countdown.stop(handle))
```

### 调色与 GSE

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `Adjust.set(parameter, value)` | 客户端 | `true`。设置当前脚本拥有的临时调色覆盖。 |
| `Adjust.clear(parameter)` | 客户端 | `true`。清掉当前脚本对该参数的覆盖，回到剩余调色状态。 |
| `Adjust.setPersistent(player, parameter, value)` | 服务端 | `true`。把参数设置写入对应玩家的调色存档。 |
| `GSE.spawn(effect, x, y, z, dimension?)` | 两侧 | 特效句柄字符串。用注册过的特效 ID。服务端在指定维度创建临时世界效果，客户端在当前关卡创建本地效果。 |
| `GSE.setParam(handle, name, value, dimension?)` | 两侧 | `true`。只能改当前实例持有的特效。参数名及取值按效果定义，接受数值、布尔值或 GSE 参数字符串。 |
| `GSE.remove(handle, dimension?)` | 两侧 | `boolean`。移除自己创建的实例。服务端要在与创建时相同的维度操作。 |

调色参数有 `exposure`、`saturation`、`vibrance`、`contrast`、`vividness`、`sharpness`、`brightness`、`highlights`、`shadows`、`blacks`、`temperature`、`tint`、`gamma`。`exposure` 用 EV，范围 `-4–12`，其他参数按 `-300–300` 的百分比风格数值调节。`0` 是中性。要结束一段临时效果，用 `Adjust.clear` 把这一层交回原来的调色状态。

想先看见一个实际特效，可以在主世界找一处眼睛能看见的空位，填好下方坐标，把它做成服务端脚本 `tutorial/glow.lua`。发布启用时生成带颜色的光斑，40 tick 后回收。

```lua
local x, y, z = 0.5, 65.5, 0.5 -- 换成附近空位，允许小数
local dimension = "minecraft:overworld"
local effect = GSE.spawn("gfbs_main:example_glow_quad", x, y, z, dimension)
GSE.setParam(effect, "intensity", 2.5, dimension)
print("光斑句柄", effect)
task.wait(40)
GSE.remove(effect, dimension)
```

同一个例子用在客户端脚本时，去掉三个 GSE 调用尾部的 `dimension` 参数，只能在你当前关卡看见本地实例。服务端脚本要在已加载区块生成。禁用或重启实例会清理它名下仍存在的临时 GSE。

### 事件、客户端消息和 CC:I/O

| 调用 | 运行侧 | 返回值与用法 |
| --- | --- | --- |
| `print(...)` | 两侧 | 写入日志和 IDE 输出。多个参数用空格分开。 |
| `Events.on(event, fn)` | 两侧 | 数字监听 ID，回调签名见下表。每个入口最多 `64` 个监听。 |
| `Events.off(id)` | 两侧 | `boolean`。移除本实例的监听，找不到该 ID 时为 `false`。 |
| `Clients.emit(event, ...)` | 服务端 | 发出信号的客户端数量。客户端用同名 `Events.on` 接收。 |
| `CCIO.send(x, y, z, computer, topic, ...)` | 服务端 | `boolean`。向主世界这座桥接器当前连接的指定电脑排入 `gfbs_script` 事件。`computer` 是整数电脑 ID。 |

`Clients.emit` 是即时消息。客户端需要装好对应修订，且已经执行到订阅语句。在接收侧开启后看一下 `/GFBsMain gmaplua status`，等客户端应用完成再试。后来进场的玩家会执行入口的初始化，之前的消息不会再发一次。需要迟到玩家看到某个世界状态时，可以用服务端原生设备接口维护状态，客户端事件主要用来补临时画面和提示。

| 事件名 | 运行侧 | 回调参数 |
| --- | --- | --- |
| `player.join` | 服务端 | `uuid, name` |
| `player.leave` | 服务端 | `uuid` |
| `player.dimension` | 服务端 | `uuid, dimension`，维度是到达侧 |
| `block.break` | 服务端 | `x, y, z, dimension, uuid`，对应玩家破坏方块事件 |
| `world.unload` | 服务端 | `dimension`，维度正在卸载 |
| `world.fillDone` | 服务端 | `jobId, changed, volume`，全工程可监听，按 ID 筛选自己的任务 |
| `ccio.message` | 服务端 | `computerId, topic, ...`，来自执行 `gmap.send` 的电脑 |
| `dmr_startup_*`、DMR 融毁事件 | 服务端 | 时间线多数节点无参数，见下方列表。 |
| `Clients.emit` 的自定义名称 | 客户端 | `...` 是原样发送的参数，无附加的事件名参数。 |

事件名区分大小写，最多 `128` 个 UTF-16 代码单元。网络消息支持 `nil`、布尔值、有限数值和短字符串。每个字符串最多 `256` 个 UTF-16 代码单元。`Clients.emit` 可带最多 `16` 个值，`CCIO.send` 的 `topic` 加后续数据合计最多 `16` 个值。电脑发出的 `gmap.send` 在话题之后最多带 `14` 个值，因为地图回调还要收到电脑 ID 和话题。表要拆成字段再传。

#### 实作服务端触发、客户端表现

挑一个测试用方块，把坐标记下来。先新建客户端脚本 `tutorial/signal-client.lua`，写入下面的代码并启用。在输出看见 `入口效果已就绪` 后再启用发送端。

```lua
local generation = 0

Events.on("tutorial.entry_pulse", function(contrast, holdTicks)
    generation += 1
    local current = generation
    Adjust.set("contrast", contrast)
    print("收到入口信号", contrast)
    task.wait(holdTicks)
    if current == generation then
        Adjust.clear("contrast")
    end
end)

print("入口效果已就绪")
```

再新建服务端脚本 `tutorial/signal-server.lua`，把 `target` 换成测试方块的坐标。启用后回到游戏，拆掉该方块。客户端会提高两秒对比度，重新打开 IDE 能看到 `收到入口信号 20`。服务端日志记录信号发往了几个客户端。要再触发，放回方块重新拆一次。`generation` 让上一轮延时结束时不会提前清掉新一轮的效果。

```lua
local target = {x = 0, y = 64, z = 0}

Events.on("block.break", function(x, y, z, dimension, uuid)
    if dimension ~= "minecraft:overworld" then
        return
    end
    if x == target.x and y == target.y and z == target.z then
        local sent = Clients.emit("tutorial.entry_pulse", 20, 40)
        print("已发往客户端", sent, "触发者", uuid)
    end
end)
```

要接入真实的设施演出，可把服务端回调换到 `dmr_meltdown_start` 等时间线节点，按演出所需调用设备或发送同样的客户端消息。GF-LUA 监听 DMR 时直接 `Events.on` 对应的名字即可。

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

#### 实作 CC:Tweaked 电脑发一条消息再收回执

在**主世界**把 GFBS CC:I/O 桥接器连到有 CC:Tweaked 的电脑，记录桥接器方块坐标。先启用下方的 GMAP-LUA 服务端脚本，修改 `bridge` 里的三个坐标。

```lua
local bridge = {x = 0, y = 64, z = 0}

Events.on("ccio.message", function(computer, topic, text)
    if topic ~= "tutorial.ping" or type(text) ~= "string" then
        return
    end
    local reply = "收到 " .. string.sub(text, 1, 240)
    local sent = CCIO.send(bridge.x, bridge.y, bridge.z, computer, "tutorial.pong", reply)
    print("已向电脑回复", computer, sent)
end)
```

接下来这段应写进 **CC:Tweaked 电脑**，可以在电脑终端用 `edit map_ping` 新建，然后运行 `map_ping`。`peripheral` 和等待电脑事件的 `os.pullEvent` 都是由 CC:Tweaked 提供的。

```lua
local gfbs = assert(peripheral.find("gfbs"), "请接上 GFBS CC:I/O 桥接器")
gfbs.invokeApi("gmap.send", "tutorial.ping", "维护终端")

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

这条回执走 `gfbs_script`，电脑收到的第一个附带值是 `topic`。CC:I/O 电脑直接订阅 DMR 等设备事件时用的是 `gfbs_event`，第一个附带值是事件 ID。写桥接脚本时，可以给自己用的话题加上设施或模块前缀，避免同一张地图上几台电脑把消息串到一起。

## 排错

| 现象 | 先查什么 |
| --- | --- |
| `F9` 没反应 | 关闭聊天或其他界面，确认在游戏按键设置里「切换 GMAP-LUA IDE」未冲突。试 `/GFBsMain gmaplua edit`，检查服务端版本与 OP3 权限。 |
| `Ctrl+S` 后没输出 | 看文件的启用状态、输出过滤条件和运行侧。新文件先右击「启用并实行」，只挂监听的脚本还要触发对应事件。 |
| 「问题」为空，运行仍报错 | 看「输出」的错误堆栈。语法通过后，宿主仍会检查实际参数、区块、设备或玩家是否可用。未处理的异常会停止该脚本，改好源码再保存或重启。 |
| 找不到模块、模块已禁用 | 检查虚拟路径全名、扩展名、模块类型和启用状态。先启用被依赖模块再启用入口。 |
| `attempt to call nil` 或表访问错误 | 核对拼写、`local` 作用域及运行侧。服务端函数写到客户端，或把宿主调用挪进 `task.parallel`，对应全局值可能是 `nil`。 |
| `Position is outside the loaded world` | 核对世界边界、坐标和维度，走近目标加载区块后再重试。服务端缺省维度为主世界。 |
| `Host operation budget exhausted for this tick` | 把工作拆到多个 tick；小批量循环可用 `task.wait(1)`，大区域写入用 `World.fill`。把每 tick 的大量日志换成进度摘要。 |
| 客户端没有收到 `Clients.emit` | 确认客户端已应用当前修订，回调的事件名完全一致，并在发送前启用了监听。观察发送端返回的数量和两侧日志。 |
| 暂停后看不到刚改的代码 | 调试的是发布版。先 `Ctrl+S`，再用「重跑」确认断点的位置。 |
| 重连后临时状态从头开始 | 脚本入口会初始化新实例。要随世界保存的状态用对应的原生持久化入口，临时画面则在初始化或收到新事件后重建。 |

[GFBS : Main 2AlpBv.1042 发布说明](https://github.com/LytharaLab/GFBS-Main/releases/tag/alpbv1042)
