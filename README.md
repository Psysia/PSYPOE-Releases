# PSYPOE — Path of Exile 2 Crafting Simulator & Planner

**流放之路 2 做装模拟器**　·　Windows x64　·　English / 繁體中文

**[Download PSYPOE.exe · 下载轻量版](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe)**　·　[Release notes](https://github.com/Psysia/PSYPOE-Releases/releases/latest)　·　[English guide](#english)　·　[中文指南](#第一次使用)　·　[Credits](NOTICES.md)

**No GitHub login needed.** Paste your gear, mark the modifiers you want to keep and compare two ways to reach your target. Then check what a matching finished item costs on Trade2.

**免登录下载与更新。** 一双「龍鱗長靴」已经有六条「詞綴」，只想换掉两条。保留哪四条，剩下的先改哪一条，自己做还是直接买？从游戏里复制装备，按 **Ctrl+V** 就能开始。

![PSYPOE workbench showing the current boots, protected rolls, targets, a preview and two crafting routes](images/01-workbench.png)

**One file, about 27 MiB.** PSYPOE uses Windows WebView2. If missing, the included Microsoft installer downloads and sets it up automatically. The workshop opens as soon as it is ready.

**只需一个 EXE，约 27 MiB。** 已有 WebView2 会直接进入工坊。缺少时由微软安装器自动联网下载安装，完成后继续打开工坊。换电脑时如需个人存档，请先[导出备份](#本地工作区)。

## Walkthrough

[Keep or replace](#keep-or-replace)　·　[Routes](#two-strategies)　·　[Branches](#follow-a-roll)　·　[Budget](#spending-limit)　·　[Craft or buy](#craft-or-buy)　·　[Runes](#rune-modifiers)

### Keep or replace

Keep life, evasion and two resistances. Pick movement speed and lightning resistance as the new goals.

保留「生命」「閃避值」和两条抗性，把「移動速度」和「閃電抗性」设为目标。需要换掉的旧「詞綴」要标成「換掉」。

![A six-mod item with four protected rolls and two replacements](images/02-existing-item.png)

### Two strategies

If you have only one base, compare the chance of getting there on that item. If you have spares, look at the expected cost too.

同一双鞋，单件成功率从 1.33% 提到 3.82%，期望材料费也涨到三倍多。点开两条路线，看哪一步拉开了差距。

![The best-chance and lowest-cost plans use different first moves and material budgets](images/03-two-routes.png)

### Follow a roll

The bar under each step shows how likely each outcome is. A 17.19% hit fills just over one sixth of the bar. Click the result you rolled to continue from the changed item.

每一步底部的色条按实际概率分段。比如「命中」17.19%，蓝色只占约六分之一。点对应分支查看「詞綴」池和权重，选中游戏里实际出现的结果，再接着规划。

![One outcome has a 17.19 percent chance on this branch](images/04-branch-map.png)

### Spending limit

See how far the same budget goes with one item or with repeat attempts. Enter the cost of an equivalent starting item before comparing.

只用手上这一件和允许重做，预算内达标的机会会不同。图中假设备用底材无需另购，实算时记得填重做单价。

![A spending cap applied to one item and to repeated starts](images/05-spending-limit.png)

### Craft or buy

Trade2 searches carry over the base, protected tiers and targets. PSYPOE checks up to ten listings and flags prices it cannot verify.

市集查价会沿用当前底材、目标和保留条件。图里的 **7 D 是手动试价**。没有符合条件的成品时，工坊会告诉你缺少可比价格。

![Expected crafting cost compared with a manually entered example price](images/06-craft-or-buy.png)

### Rune modifiers

Try the Katla’s Gloom glove example in **F1**. The first step includes any socket and rune still needed.

用 **F1** 打开「卡特拉的愁悵」范例，按部位筛选「衰敗」目标。已经镶嵌的部分不会重复计费。

![Glove modifiers unlocked by Katla’s Gloom and the cost of preparing a socket](images/07-rune-mods.png)

These examples use saved prices. Check the selected league and refresh the quotes before committing materials. Only the modeled actions and available prices enter the comparison. The estimates do not guarantee a particular roll or sale.

图片里的报价是示例。使用前请核对交易联盟、刷新时间、缺失价格和重做成本。路线比较限于已建模的操作，实际结果请以游戏为准。

## English

[Download PSYPOE.exe](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe) and run it on Windows x64. Use **EN** in the toolbar to switch languages. The EXE includes the catalog, artwork, Rust/WebAssembly solver and poe2brain trade module. You do not need to install Python or configure a provider. For your first download, check the SHA-256 on the release page. PSYPOE does not have a Windows Authenticode signature.

Each launch checks GitHub for the latest stable release. Select **Update & restart** to install it, or check again in **Preferences**. The app verifies the signature and restores your current item and edit history. You can cancel during download. Keep the EXE in a writable folder.

If WebView2 is missing, stay online for automatic setup. If setup fails, check the connection and installation permissions, then choose **Retry**. You can also install [Microsoft WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and reopen the app. Local planning and PNG export work offline once WebView2 is available. Live prices require internet access.

1. Copy a normal, magic or rare item in the game. Press **Ctrl+V** in PSYPOE. Check the base, item level, rolls and fractures before import.
2. Set existing modifiers to **Keep**, **Replace** or **Any**. Use **/** to choose multiple targets by tag and tier. Higher tiers qualify by default.
3. Compare **Best chance** with **Lowest cost**. Open **Map** to inspect weighted outcomes, follow an actual roll or replan from a finished step. Export an SVG, an item PNG or a text checklist.
   To test a specific starting move, open **First moves**, search for a material and select **Try**. The app replans both strategies and their budgets. Select **Restore auto** to compare all starts again.
4. Select **Check listings** in the workshop. The [bundled trade module](NOTICES.md) returns up to ten price-sorted samples. PSYPOE checks actual modifier tiers and excludes ambiguous listings. You can also enter an asking price manually. Enter the price of an identical replacement and choose **Replan**. **Budget** compares the current item with repeated independent starts. Use **Shop at this limit** to transfer the cap to the official Trade2 search. Check listings and combined stats manually.
5. Prices refresh at launch and on **F5**. The desktop app retains a fallback snapshot. Unpriced actions are excluded from cost rankings. Switch between Chaos, Exalted and Divine Orbs without changing the model. Item data and weights ship with application releases.

**Ctrl+S** opens local saves, **Ctrl+O** imports JSON, **Ctrl+Z / Y** undo and redo. Save your current item before exporting a full backup. **F1** opens help and data coverage. Click the current item to browse bases or a currency icon to inspect a material. Click a step name to explore its outcomes. Try the **Katla’s Gloom** example in **F1** to see how socket availability, rune modifiers and first-step costs interact. Preferences include two dark palettes, a light theme, compact layout, T1–T3 highlights, internal tags, bundled artwork and session restore.

Pasted text stays local. Exchange requests use public league and category names. Images load from the app. The listing provider or Trade2 receives the league, base and filters when you ask to check listings or follow a trade link. A comparison is valid for five minutes, subject to availability. Results and manual asks stay out of saved item exports. The app does not interact with the game client or place orders. All chances and costs depend on modeled actions, allowed materials, weights and prices.

## 第一次使用

![PSYPOE 繁中工作台](images/workbench.png)

下载并打开 [PSYPOE.exe](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe)。内置图集、资料表、Rust 求解器和 [poe2brain 市集查询模块](NOTICES.md)。无需安装 Python 或配置查询工具。EXE 暂无 Windows Authenticode 签名，首次下载可对照发布页的 SHA-256 校验值。

启动后工坊自动检查 GitHub 正式版，有新版时点「更新並重新啟動」。下载期间可以取消，替换前会自动验签。程序会恢复当前装备和编辑记录。手动检查在「偏好設定」。若旧版无法更新，关闭后手动替换一次 EXE 即可。请将 EXE 放在有写入权限的文件夹内。

缺少 WebView2 时，请保持联网，等待微软安装器完成。若安装失败，检查网络与安装权限后点击重试，也可以从[微软官网](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)安装 WebView2 再打开工坊。之后可以离线规划并导出图片，实时行情与市集查询需要联网。

1. 在游戏中指向普通、魔法或稀有装备，按 **Ctrl+C**，切回 PSYPOE 按 **Ctrl+V**。核对底材、物品等級、实际数值与「破裂詞綴」。遇到重名或多个可能来源时，可尝试 **Ctrl+Alt+C** 的详细文本，也可以逐条选择。想先试手，可按 **F1** 载入「匕首」、满六条或「卡特拉的愁悵」范例。
2. 选择「保留」「換掉」或「不限」。点被替换行的「改成…」可直接选择新目标。原有同族存在更高階时，会先定位到等級允许的最高階。默认避开可能误删保留项的操作。若要尝试带风险的路线，可在「製作設定」中启用并查看误删概率。已锁定的「破裂詞綴」无法换掉。
3. 按 **/** 搜索名称、ID、階級和标签，可以同时选中「火焰」「閃電」「異常狀態」等多个标签，筛选会取交集。默认接受更高階，勾选「限此階」可限定目标。被标记为「換掉」的旧詞綴需要消失。
4. 在目标下方的「製作路線」对比「成功率最高」和「成本最低」。点步骤中的图标查通貨用途、价格和限制。点步骤名称或「分支圖」查看各个结果、权重和概率，选中游戏里的实际结果。一次消耗产生的多个结果会分开展示，费用只收一次。步骤不完整或误删保留项时，重新贴上真实装备再规划。
5. 在右侧切换「原裝」与「成品」。绿色数值来自导入，蓝绿色数值来自预览，可以切换上下限和中间值。放大后可查看各条标签。用「成品加工」估算额外材料，用「材料清單」导出分支步骤、平均用量与实际消耗。

手头已有特定通貨时，打开「比較起手」，输入名称或材料 ID，点「試用」。工坊会固定第一步，重算后续两条路线和预算。点「恢復自動比較」即回到自由选择。试用不会消耗材料，也不会写入装备存档。

### 从实际结果继续规划

![分支图中的节点标明费用、权重与后续成功率。右侧按实际结果选择下一步。](images/branches.png)

示意图使用内置范例。查看或导出分支时，已付费操作的后续抽取会标为「同次操作」。

## 自己做还是买

点右侧「查詢成品價格」核价，或在「市集比價」手动填入 C、E、D 标价。EXE 使用内置模块按需查询国际服 Trade2。若搜不到可核实的挂单或服务限流，仍可点「市集搜尋」修改筛选和价格上限，或输入已核实的报价。

1. 工坊要求同底材、目标「詞綴」及保留项原階或更高階。Trade2 按价格排序、合并同一卖家，最多取前 10 件。工坊再核对文本、替换项及「汙染」状态。勾选「保留項已知數值完全相同」可进一步比对导入实值。
2. 只有核对通过的最低挂牌价才会参与自动比较。样本中位价只描述这些低价样品。市集显示的匹配总数可能包括无法确认的复合数值。5 分钟后需要重查。若挂牌差距过大、供应不足或权重未核实，先看提示和排除原因。
3. 第一件按已持有计算。未填匹配的重做单价时，制作只计材料。若要反复购入半成品，在比价页填入**相同起始装备**的单价，点击「重新規劃」。工坊会重新比较可用路线。
4. 点「用成品價試算達標率」可比较同样一笔预算下的成功率。只有一件可用时看「只用目前這一件」。另列的加工、交易所需「金幣」与旧装备残值不进入自动价差。

程序不会操作游戏、联系卖家或下单。打开市集后请核对实际数值和可购买状态。更多

## 底材与通貨

工作台围绕当前装备连续排列。点**装备图片或名称**打开「底材圖鑑」，点顶部**「通貨」**打开材料库。输入中英文名称，悬停或用 Tab 聚焦查看详情。底材、通貨和步骤图标已内置。共用图标的不同階通貨另标 Ⅱ、Ⅲ。偏好设置提供靛蓝和暖橙两种深色配色、浅色主题与「放大底材圖示」。

### 暖橙配色与底材图鉴

![暖橙配色与放大的底材图示](images/portrait.png)

![按名称与等级浏览底材](images/bases.png)

## 符文与目标

以「卡特拉的愁悵」为例。选好「手套」后，点「符文詞綴」→「卡特拉的愁悵」→「火焰」，筛选相应的「衰敗」目标。确认实际的「插槽」状态。工坊会把需要的「巧匠石」和「符文」列在首步，已镶嵌的部分不重复计费。也可以先在「通貨」选择「解鎖詞綴的符文」，再反查适用底材。

![选定手套后查找能解锁目标的符文](images/runes.png)

六组「符文」提供 128 个不同的「詞綴」ID。按底材过滤后共有 771 条适用记录，采用 [Craft of Exile](https://beta.craftofexile.com/?game=poe2) 社区权重估算。可另行设置「瑟雷的凱旋」「阿斯垂德的創造」「傳承．瑟雷之握」调整上限。涉及转化、摧毁或改变「汙染」结果的特殊增幅只显示效果和材料费用。

## 行情与资料

桌面版**每次启动**会在后台查询国际服交易联盟和 [poe.ninja](https://poe.ninja/poe2) 行情。按 **F5**、**Ctrl+R** 或点击刷新按钮可立即重查。界面显示取得时间，更新后自动重算两种策略，原装备与目标会保留。切换 C（混沌石）、E（崇高石）、D（神聖石）只改变显示单位。工作台、材料库、材料详情和行情编辑器共用选择。输入单价后切换单位会换算草稿。D 和 C 的汇率始终以 E 编辑，避免循环定价。

网络失败时使用最近快照。部分分类失败会标明缺项，缺报价的操作不参与最低成本排行，可自行补价。同一联盟的手动价格优先使用。当前路线的试选分支可能在重算时重置，已确认的消耗保留当时报价。独立 HTML 副本支持快照与手动调价。

底材、詞綴、标签、配方与权重随应用版本更新。按 **F1 → 資料版本與涵蓋範圍** 查看当前底材、参考补丁、报价覆盖率和未核实项。最优路线限于已建模的操作、可用材料、限制及重试次数。特殊池与催化倍率需要单独启用，

## 本地工作区

| 快捷键 | 功能 |
|---|---|
| Ctrl+V / 斜杠 | 导入装备 / 搜索目标 |
| Ctrl+Z / Ctrl+Y | 撤销 / 重做 |
| Ctrl+S / Ctrl+O | 打开工作区 / 导入路线或备份 JSON |
| F5 / Ctrl+R | 更新行情并重算 |
| F1 / Esc | 快速入门 / 关闭当前面板 |

工作区支持搜索、置顶、保存副本和整批备份。导入备份前会显示新增与重复条数。备份包含已保存的装备、目标、选项和消耗记录。迁移电脑前请先保存正在编辑的装备，再备份。JSON 文件可能包含你保存的物品名与备注式存档名，分享前请自行检查。

桌面版数据保存在 `%LOCALAPPDATA%\PSYPOE`。可在偏好设置关闭还原上次装备、隐藏内置图示，或开启紧凑模式与内部标签。装备文本在本机解析。图片从内置包读取。行情请求使用公共联盟和材料分类。只有主动查价或打开市集才会把联盟、底材和筛选条件交给查价工具或官方站点。程序不会向市集发送粘贴原文、个人存档或物品自定义名称。原始挂单和手动试价不会写入 PSYPOE 存档。

![PSYPOE brand illustration with the project name beside a dagger](images/psypoe-brand.png)

## Data credits

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Path of Exile 2 and its game assets belong to their respective owners. [Credits, component sources and licenses](NOTICES.md)

这是独立的免费玩家工具。此仓库仅提供下载、使用说明和第三方许可。GitHub 自动生成的 Source code 压缩包只包含这些公开资料，使用工坊请下载 **PSYPOE.exe**。
