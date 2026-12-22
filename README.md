# PSYPOE — Path of Exile 2 Crafting Simulator & Planner

**流放之路 2 做装模拟器**　·　Windows x64　·　English / 简体中文 / 繁體中文

**[Download PSYPOE.exe · 下载轻量版](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe)**　·　[Release notes](https://github.com/Psysia/PSYPOE-Releases/releases/latest)　·　[English guide](#english)　·　[中文指南](#第一次使用)　·　[Credits](NOTICES.md)

Paste your gear or a Trade2 search. Keep the mods you care about, compare two routes, then try a roll and see what it cost. Return to the planner with the result or check what a matching item sells for.

粘贴游戏里的裝備或市集搜索链接，标出要保留的詞綴，比较两条路线。自己试做几步，看看花了多少，再带着结果回到规划，或查查直接买成品要多少钱。

<!-- PSYPOE-CHANGES-BEGIN -->
## [v1.9.3 · 更新说明 / Patch notes](https://github.com/Psysia/PSYPOE-Releases/releases/tag/v1.9.3)

- 在真实模式或工作台使用骨头后，绿色密文会占住一格，可以继续做装。
- 粘贴明确标注为未揭露的「褻瀆詞綴」时可确认来源，也可以手动补录。
- 「鮮血標記」和「熔爐標記」可选「先標記」或直接「重鑄」。

<details>
<summary>展开全部更新条目 · All changes in Chinese and English</summary>

### 褻瀆占位

- 在真实模式或工作台使用骨头后，绿色密文会占住一格，可以继续做装。
- 已占位的「裝備」可以保存、导出、重新导入或转回规划。
- 准备选「詞綴」时再打开「靈魂之井」，按当时的装备重算候选。
- 使用骨头时结算材料与满词替换，揭露时不会重复扣费。
- 「深淵迴響之兆」可在揭露前启用，确认时只结算实际重骰次数。

### 录入与规划

- 粘贴明确标注为未揭露的「褻瀆詞綴」时可确认来源，也可以手动补录。
- 骨头选「不清楚」时默认按最低可用阶级估算，揭露前可以更正。
- 未揭露的「褻瀆詞綴」计入「破裂石」的四条门槛，且不会被选中。
- 开启特殊池估算后，规划可用已占位的「詞綴」完成同侧最后一个目标。
- 规划「褻瀆」时，只有首轮未命中且选择重骰的分支才计入重骰费用。

### 標記与重鑄

- 「鮮血標記」和「熔爐標記」可选「先標記」或直接「重鑄」。
- 一件装备可保留一个「鮮血標記」和多个「熔爐標記」。
- 「重鑄台」一次结算所有标记，保留未揭露的「褻瀆詞綴」。
- 占位、揭露、标记和「重鑄」都可以分别撤销。

### Deferred Desecration

- Using a bone leaves a green, occupied slot so you can keep crafting in Stash or Workbench mode.
- Save, export, import or return to planning with the unrevealed slot intact.
- Open the Well of Souls when ready to roll options against the current item.
- Bones and full-item replacements settle immediately, with no second charge on reveal.
- Arm Omen of Abyssal Echoes before revealing and pay only for rerolls used on confirmation.

### Item entry and planning

- Import explicitly labelled unrevealed Desecrated modifiers or add them manually.
- Unknown bones default to the lowest eligible tier and can be corrected before revealing.
- Unrevealed Desecrated modifiers count towards the four-modifier fracture requirement but cannot be fractured.
- Enable special pool estimates to plan a paid reveal for the last goal on the occupied side.
- Planning charges for an Echo only on branches that reroll after missing the first reveal.

### Marks and reforging

- Choose between marking first and immediate reforging for Bloodmarks and Forgemarks.
- Keep one Bloodmark and multiple Forgemarks on the same item.
- Resolve all pending marks at the Reforging Bench without revealing a reserved Desecrated modifier.
- Undo slot placement, revealing, marking and reforging separately.

</details>
<!-- PSYPOE-CHANGES-END -->

![PSYPOE 1.9.0 · An active Omen, the current item tooltip and the modifier pool](images/stash-190.png)

| [▶ English overview · 1 min 08 s](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-EN.mp4) | [▶ 中文介绍 · 1 分 18 秒](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-ZH.mp4) |
|:---:|:---:|
| [![Watch PSYPOE in English](images/overview-en.jpg)](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-EN.mp4) | [![观看 PSYPOE 中文介绍](images/overview-zh.jpg)](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-ZH.mp4) |
| [Download MP4](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-EN.mp4) · [Subtitles](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-EN.srt) | [下载 MP4](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-ZH.mp4) · [独立字幕](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Overview-ZH.srt) |

**Windows x64 · Single EXE · No GitHub sign-in.** Both videos include voiceover and captions. Prices and listings are examples. WebView2 installs automatically if needed.

**单文件轻量版，免登录下载和更新。** 两版视频均含女声和字幕，演示采用示例行情。缺少 WebView2 时会自动联网安装。换电脑前请先[导出备份](#本地工作区)。

## Walkthrough

### Neon · 霓虹皮肤

![Plan · shared toolbar, modifier list, item preview and budget](images/plan-182.png)

**Neon is the default.** Your saved skin is preserved. Change it in **Preferences → Interface skin**. Both skins use the same toolbar. Choose **Craft** to try a roll, then **Plan** to continue with the result.

**霓虹现为默认皮肤。** 已保存的皮肤选择会保留，可在 **偏好設定 → 介面樣式** 切换。两套皮肤共用经典顶栏。点「模擬做裝」试做，再点「返回規劃」带回结果。

The bench keeps the modifier pool open. Tags wrap below each modifier, even in narrow windows. Orbs and Omens use the same six-column grid. Open **Bill** next to the tracked totals and **Trade** beside the current item.

做装台右侧展开詞綴池。标签默认显示在各条詞綴下方，窗口较窄时自动换行。「通貨」和「預兆」每行六格，悬停可查看完整效果。记账金额旁可打开「帳單」，当前裝備旁可打开「市集搜尋」。

### 真实模式 · Stash

在规划中点「帶入真實模式」沿用当前「裝備」和目标。也可以进「模擬做裝 → 真實模式 → 選白裝底材」，从普通白裝或「卓越」底材开始。三处底材图鉴都能选「卓越 · 品質」或「卓越 · 額外增幅槽位」。

右键激活「預兆」后会亮起红框。右键拿取「通貨」，左键点仓库中央的「裝備」。悬停看属性，按 Alt 查看详情。按住 Shift 连点可重复使用，消耗「預兆」或遇到需要选择的步骤时会停下。Esc 放下，Ctrl+Z 撤销。用「自訂」调整主「通貨」页下方的 14 个快捷格。

Choose **Craft in stash** to bring in your current gear and goals. To start over, choose **Craft → Stash → Normal base**, including exceptional bases. Right-click an Omen to activate it, right-click currency, then click the center item. Hold Shift for repeated clicks. Hover with Alt for details. Press Esc to put down the currency. Edit the 14 shortcuts below Currency.

<details>
<summary>深淵与靈魂之井 · Abyss and the Well of Souls</summary>

在「深淵」页激活「左旋死靈術之兆」，对手套使用「古老的肋骨」。绿色密文会占一个「前綴」。可以带着它继续做装、保存，或用「破裂石」处理其他「詞綴」。下图有五条，其中四条可选，每条概率 25%。

Activate Sinistral Necromancy and use an Ancient Rib on the gloves. A green line reserves a prefix. Keep crafting, save the item or fracture another modifier. The example below has five modifiers and four possible fracture outcomes at 25% each.

![Abyss tab · bone groups, active Omens and the first reveal estimate](images/abyss-190.png)

![Reserved prefix · four possible fracture outcomes](images/reserved-193.png)

想选词时点「靈魂之井」。粘贴或补录时不记得用了哪种骨头，选「不清楚」，工坊按可用的最低档估算，揭露前可以更正。按 1–3 选候选，Esc 暂离。右侧显示对应抽次的权重。骨头使用时计费，确认时只结算实际重骰用的「深淵迴響之兆」。

Open the Well of Souls when ready. If the bone is unknown on import or manual entry, the lowest eligible tier is used for estimates. You can correct it before revealing. Press 1–3 to inspect an option and its draw weights or Esc to resume later. The bone is billed on use. Confirmation adds only the Echoes spent on rerolls.

![Well of Souls · the selected option and the second draw’s weights](images/well-193.png)

[确认前的悬停预览 · Before confirmation](images/well-hover-193.png) · [确认后的来源色 · Applied modifier](images/well-result-193.png)

</details>

### 池内多选 · Modifier pool

打开「多選」，直接勾选想要的「詞綴」。比如两个「後綴」空位里只求一条抗性，勾选可接受的抗性和階級，选「任一命中」并试算两次。两条都要抗性，改成「至少 2 條」。要每个勾选的词族同时出现，选「全部命中」。同一条的不同階級只占一个命中。

Shift 可连选，搜索后可全选结果。「比通貨」列出同抽数下的前三种组合。「分布與目標」显示每种命中条数的概率。图中选了三条 T1，要求两抽至少命中两条。点组合只会切换预览，按一次「使用」只执行一次。

Enable **Multi-select** in the pool and switch between **Any**, **All** and **At least**. Different tiers of one mod count once. Shift-click a range or select the filtered results. **Compare** previews three recipes at the same roll count. **Breakdown** shows the distribution and can send compatible goals to Plan. The example requires two of three T1 picks in two rolls.

![Two of three selected modifiers, a two-use forecast and three alternative recipes](images/pool-190.png)

### 指定加工与抗性转换 · Targeting and conversion

**Targeted materials** · Select a Bloodvial to preview an eligible suffix and its equal-weight estimates. Choose a modifier below the material or press **Use** to choose. The only eligible target is selected automatically.

**指定詞綴**　选中血瓶，右侧立即预览一个可选後綴对应的候选池。权重为等权估算。可以在材料下方点选，也可以按「使用」后选择。只有一条可选时会自动选中。

**分批标记**　选择「先標記」即可保留一个「鮮血標記」和多个「熔爐標記」。点「重鑄台」一起锁定结果，已经占位的「褻瀆詞綴」会保留。

**Mark first** to combine one Bloodmark with multiple Forgemarks. Resolve them together at the Reforging Bench while keeping the Desecrated slot unrevealed.

<details>
<summary>Bloodvial example · 查看血瓶的後綴选择和权重</summary>

![Choose a suffix and review the estimated Bloodvial pool](images/blood-182.png)

</details>

**Planning a conversion** · On the sample boots below, the last suffix has a 1.87% chance to roll T1 Cold Resistance directly. T1 Fire and Lightning add 3.73% via Chilling Flux. The full route reaches 5.60%. Only conversion branches pay for Flux. These odds depend on the item and available materials.

**自动转抗**　图中的长靴只剩一个後綴空位，限定使用「崇高石」与「冰寒熔劑」。直接命中 T1 冰抗的概率为 1.87%，先出 T1 火抗或雷抗再转冰的分支合计 3.73%，整条路线达标率为 5.60%。只有转抗分支计算「熔劑」费用。更换底材、保护项或可用材料后会重新计算。

![Direct T1 Cold versus rolling Fire or Lightning and using Chilling Flux](images/flux-182.png)

**Resistance conversion.** Mark a resistance suffix **Remove**, then open **Change to…**. The Flux shortcuts show the chance to convert that particular suffix and the risk to kept modifiers. An equipped Serle’s Triumph gives the example boots a fourth suffix.

**转抗**　把抗性後綴标为「移除」，点「改成…」查看「熔劑」能转出的目标、抽中这条的概率和误删风险。下图的长靴已镶嵌「瑟雷的凱旋」，有 4 条後綴。

<details>
<summary>Seven-mod example · 查看七条詞綴转抗示例</summary>

![Seven modifiers with one locked cold resistance and one fire resistance changing to lightning](images/seven-18.png)

</details>

### Classic · 经典界面

![PSYPOE 1.7.2 planner with prefix and suffix capacity, currency odds and a rare item preview](images/plan-17.png)

The Classic screenshots use PSYPOE 1.7.2. All examples use sample prices. The videos show an earlier version.

经典界面截图来自 PSYPOE 1.7.2。示例使用演示行情，视频保留旧版操作演示。

[Craft](#roll-on-your-item)　·　[Odds](#compare-currency-odds)　·　[Materials](#browse-materials)　·　[Spending](#track-your-spending)　·　[Double corruption](#double-corruption)　·　[Planning](#keep-or-remove)　·　[Budget](#spending-limit)　·　[Craft or buy](#craft-or-buy)　·　[Runes](#rune-modifiers)

### Roll on your item

At the top left, the **lime Craft** button opens the bench. The **mint Plan** button brings the current item back to the planner. Both use the same item, targets and protection settings.

左上角的**青柠黄「模拟做装」**进入做装台，**薄荷青「返回规划」**带着当前结果回去重算。底材、目标和保护设置都能接着用。

Try the six-mod boots in **F1**. Select a Chaos Orb and preview the branch that removes maximum Mana. Filter by **Speed** and open the T2 row. In this example the chance of T2 movement speed is **3.57%** after that removal. The chance of both events together is **0.60%**. Filters only change what you see.

按 **F1** 打开六条詞綴的「龍鱗長靴」示例。选「混沌石」，预览移除「最大魔力」的分支，再按「速度」筛选。该分支抽到 T2「移動速度」的概率是 **3.57%**，算上先移除指定詞綴的概率，整条分支是 **0.60%**。筛选不会改变抽取结果。

![The bench with the mint Plan button, Chaos Orb removal branch, tier weights and conditional odds](images/bench-17.png)

### Compare currency odds

Open **Currency odds** from the planner or bench. These item level 82 boots have three prefixes and a Dexterity suffix, leaving two suffix slots open. Choose fire, cold and lightning resistance at T3 or better. Choose **Any** if a single match is enough, or **At least 2** if both rolls must match.

这双物品等級 82 的「龍鱗長靴」已有一条「敏捷」，还有两个「後綴」空位。打开「通貨命中率」，勾选 T3 以上的「火焰抗性」「冰冷抗性」「閃電抗性」。只要一条就选「任一命中」，两条都要就选「至少 2 條」。

| Currency · 通貨 | One roll · 单次命中 | Two rolls · 至少一条 | Two rolls · 两条都中 |
|---|---:|---:|---:|
| Exalted Orb · 崇高石 | 14.62% | 27.36% | 1.64% |
| Greater Exalted Orb · 高階崇高石 | 24.97% | 44.62% | 4.82% |
| Perfect Exalted Orb · 完美崇高石 | 41.96% | 68.57% | 13.91% |

The two-roll estimates use the same grade twice without omens. The second roll excludes the modifier group already added. **Apply goals and plan** counts existing matches across the full route.

表中按同一档通貨试算，不搭配「預兆」。第二抽会排除第一抽占用的群组，重新计算权重。点「套用目標並規劃」即可把已有命中算进整条路线。

![T3 or better fire, cold or lightning resistance on two rolls](images/odds-en.png)

### Browse materials

Drag the icon strip or use the arrows in **Essences**, **Special** and **Socket**. Hover or focus a tile for its effect, price and restrictions. The dropdown follows your selection. Select **Use** or press **Space** to roll.

在「精髓與合金」「特殊」「鑲嵌」里横向拖动图标栏，或点两侧箭头翻看。悬停查看材料效果、费用和限制，下拉列表与图标同步。拖动和选中不会消耗材料。

![A hovered Essence of Hysteria shows its guaranteed modifier and the risk to protected modifiers](images/material-strip.png)

### Track your spending

Select **Start tracking**, then **Use** or press **Space** to roll. The bill shows one total converted to Divine, Chaos and Exalted Orbs at each roll’s rates. Missing prices are listed separately. **Try this outcome** changes the simulated item for free. **Ctrl+Z** reverses the last action and its charge. **Restore start** keeps the bill across repeated attempts.

点 **开始记账**，再点 **使用** 或按空格抽取。D、C、E 是同一笔花费按每次操作时的行情分别折算成「神聖石」「混沌石」「崇高石」，缺报价的材料单列。**试选此结果** 不扣费。**Ctrl+Z** 同步撤销操作和费用，**还原起手** 保留账单，方便连续重做。

![One sample bill for three Chaos Orbs, shown in three units](images/ledger-17.png)

### Double corruption

Choose **Vaal ×2**. After the first corruption, select an Architect’s Orb to inspect the enchantment and destruction branches. The odds shown here are estimates. Trial outcomes never touch the game.

打开 **瓦爾 · 雙瓦**，第一次汙染后选「策匠石」，可以查看附魔和摧毁分支。这里展示的是估算概率。模拟不会操作游戏。

![Estimated double corruption branches and the enchantment pool](images/double-17.png)

**Material coverage in 1.9.0** · The catalog lists 637 entries. Across supported bases, 563 have an action or preview, 56 support manual logging only and 18 are inactive. Some previews show candidates without verified odds.

**通貨与材料覆盖范围** · 1.9.0 版共收录 637 项，跨底材有 563 项能操作或预览，56 项只支持手动记账，18 项停用。部分预览只列候选。点 **全部通貨** 可按类别、名称和效果查找。

### Keep or remove

Keep life, evasion and two resistances. Mark Mana and Dexterity for removal. With no goals the planner stops after removal. Here, set movement speed and lightning resistance as the new goals.

保留「生命」「閃避值」和两条抗性，把「最大魔力」和「敏捷」设为「移除」。不设目标就只移除。图中另外指定了「移動速度」和「閃電抗性」。

![A six-mod item with four protected rolls and two replacements](images/02-existing-item.png)

### Two strategies

If you have only one base, compare the chance of getting there on that item. If you have spares, look at the expected cost too.

同一双鞋，单件成功率从 1.33% 提到 3.82%，期望材料费也涨到三倍多。点开两条路线，看哪一步拉开了差距。

![The best-chance and lowest-cost plans use different first moves and material budgets](images/03-two-routes.png)

### Follow a roll

The bar under each step shows how likely each outcome is. A 17.19% hit fills just over one sixth of the bar. Click the result you rolled to continue from the changed item.

每一步底部的色条按实际概率分段。比如「命中」17.19%，对应色条只占约六分之一。点对应分支查看「詞綴」池和权重，选中游戏里实际出现的结果，再接着规划。

![One outcome has a 17.19 percent chance on this branch](images/04-branch-map.png)

### Spending limit

See how far the same budget goes with one item or with repeat attempts. Enter the cost of an equivalent starting item before comparing.

只用手上这一件和允许重做，预算内达标的机会会不同。图中假设备用底材无需另购，实算时记得填重做单价。

![A spending cap applied to one item and to repeated starts](images/05-spending-limit.png)

### Craft or buy

Compare the lowest modeled crafting cost with matching listings for the original goal. In the example, crafting costs an estimated **42.671 D** and the sample listing is **7 D**. The listing is about **35.67 D** cheaper. Check the league, rolls and availability before buying.

以最初的目标为例，低成本路线预期花费 **42.671 D**，符合条件的成品示例挂价为 **7 D**，按这组样例估算，直接买可省约 **35.67 D**。实际使用时请先刷新行情，核对联盟、具体数值和在售状态。

![Matching Trade2 samples and the estimated savings for the original boots](images/trade-17.png)

### Rune modifiers

Try the Katla’s Gloom glove example in **F1**. The first step includes any socket and rune still needed.

用 **F1** 打开「卡特拉的愁悵」范例，按部位筛选「衰敗」目标。已经镶嵌的部分不会重复计费。

![Glove modifiers unlocked by Katla’s Gloom and the cost of preparing a socket](images/07-rune-mods.png)

These examples use saved prices. Check the selected league and refresh the quotes before committing materials. Only the modeled actions and available prices enter the comparison. The estimates do not guarantee a particular roll or sale.

图片里的报价是示例。使用前请核对交易联盟、刷新时间、缺失价格和重做成本。路线比较限于已建模的操作，实际结果请以游戏为准。

## English

[Download PSYPOE.exe](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe) and run it on Windows x64. Select **EN**, **简中** or **繁中** in the toolbar. Click the league name to choose **Global** or **China** separately from the interface language. The EXE includes the catalog, artwork, Rust/WebAssembly solver and poe2brain trade module. You do not need to install Python or configure a provider. For your first download, check the SHA-256 on the release page. PSYPOE does not have a Windows Authenticode signature.

Each launch checks GitHub for the latest stable release. Select **Update & restart** to install it, or check again in **Preferences**. The app verifies the signature and restores your current item and edit history. You can cancel during download. Keep the EXE in a writable folder.

Starting in 1.6.3 the app checks a signed release attachment without using the anonymous GitHub REST API quota. If an older version reports a rate limit, save your work, close the app and replace `PSYPOE.exe` once. You can ignore `update.json` and `SHA256SUMS.txt` for installation.

If WebView2 is missing, stay online for automatic setup. If setup fails, check the connection and installation permissions, then choose **Retry**. You can also install [Microsoft WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and reopen the app. Local planning and PNG export work offline once WebView2 is available. Live prices require internet access.

### Start with a Trade2 search

Copy the full address of the official results page opened by your price checker and press **Ctrl+V** in PSYPOE. Global searches show up to ten listings. If Tencent requires sign-in, copy a single item from the signed-in page, paste its text and enter its asking price. PSYPOE does not read browser cookies.

| Action | What happens |
|---|---|
| **Use as base** | Import the selected item, mark mods to keep or replace and optionally use the ask as the replacement cost. |
| **Use as target** | Check the mods you want. The planner uses your current item when compatible or suggests a clean base of the same type. |
| **Compare price** | Estimate the cost of crafting against this ask without changing your workspace. The league and market must match. |

Global currency quotes come from [poe.ninja](https://poe.ninja/poe2). China prices use [POE Currency Watch](https://poecurrency.top/api.html) OCR buy quotes for personal, non-commercial use. The source caches results for an hour. Check individual sample times and fill missing prices manually.

### Start with your own gear

1. Copy a normal, magic or rare item in the game. Press **Ctrl+V** in PSYPOE. Check the base, item level, rolls and fractures before import.
2. Select **Keep** or **Remove**. To leave an item slot open, mark the modifier for removal and leave targets empty. **Any** is under **Manage → Advanced**. Use **/** to choose multiple targets by tag and tier. Higher tiers qualify by default.
3. Compare **Best chance** with **Lowest cost**. Open **Map** to inspect weighted outcomes, follow an actual roll or replan from a finished step. Export an SVG, an item PNG or a text checklist.
   To test a specific starting move, open **First moves**, search for a material and select **Try**. The app replans both strategies and their budgets. Select **Restore auto** to compare all starts again.
4. On Global, select **Check listings** in the workshop. The [bundled trade module](NOTICES.md) returns up to ten price-sorted samples. PSYPOE checks actual modifier tiers and excludes ambiguous listings. You can also enter an asking price manually. Enter the price of an identical replacement and choose **Replan**. **Budget** compares the current item with repeated independent starts. Use **Shop at this limit** to transfer the cap to the official Trade2 search. Check listings and combined stats manually.
5. Prices refresh at launch and on **F5**. The desktop app retains a fallback snapshot. Unpriced actions are excluded from cost rankings. Switch between Chaos, Exalted and Divine Orbs without changing the model. Item data and weights ship with application releases.

**Ctrl+S** opens local saves, **Ctrl+O** imports JSON, **Ctrl+Z / Y** undo and redo. Save your current item before exporting a full backup. **F1** opens help and data coverage. Click the current item to browse bases or a currency icon to inspect a material. Click a step name to explore its outcomes. Try the **Katla’s Gloom** example in **F1** to see how socket availability, rune modifiers and first-step costs interact. Preferences include three dark palettes, a light theme, compact layout, T1–T3 highlights, internal tags, bundled artwork and session restore.

Pasted item text stays local. Exchange requests use public market data. Images load from the app. When you check listings or paste a search URL, the app sends the search ID or filters to the corresponding market. Refresh online listings after five minutes and check availability before trading. Results and manual asks stay out of saved item exports. The app does not interact with the game client or place orders. All chances and costs depend on modeled actions, allowed materials, weights and prices.

### Start from a blank base

Choose **Add existing modifier** above **Target mods**. Enter a roll, then choose **Add another** to keep filling in the same item. Finish once to apply all rows. Adding or removing existing modifiers updates rarity based on the actual prefix and suffix limits. Targets never affect the starting rarity. Use the pencil by the item level to override rarity for a known item.

### Modifier protection

Open **Protection** above existing modifiers. The choice applies to both **Best chance** and **Lowest cost**.

| Mode | What happens |
| --- | --- |
| Auto | The solver compares fracturing first with other openings. Older saves start here. |
| Fracture first | Pick one existing core. A miss ends the attempt. An already locked core costs no extra orb. |
| Preserve | Check the modifiers you need. The solver excludes any modeled action that could remove one and stops if there is no safe route. |

One chosen core among six eligible modifiers has a **16.67%** chance to fracture. A modifier marked **Remove** still counts in the draw. Subsequent costs apply only on a hit. Enter a replacement price to include fresh bases after misses. Confirm the fracture on the actual listing before entering a manual ask.

## 第一次使用

1.6.3 起，检查更新直接读取签名清单，不再占用匿名 GitHub REST API 额度。旧版若提示已达请求上限，保存工作区并退出后，用新版 `PSYPOE.exe` 替换一次即可。无需手动下载 `update.json`。

![PSYPOE 繁中工作台](images/workbench.png)

下载并打开 [PSYPOE.exe](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe)。内置图集、资料表、Rust 求解器和 [poe2brain 市集查询模块](NOTICES.md)。无需安装 Python 或配置查询工具。EXE 暂无 Windows Authenticode 签名，首次下载可对照发布页的 SHA-256 校验值。

启动后工坊自动检查 GitHub 正式版，有新版时点「更新並重新啟動」。下载期间可以取消，替换前会自动验签。程序会恢复当前装备和编辑记录。手动检查在「偏好設定」。若旧版无法更新，关闭后手动替换一次 EXE 即可。请将 EXE 放在有写入权限的文件夹内。

缺少 WebView2 时，请保持联网，等待微软安装器完成。若安装失败，检查网络与安装权限后点击重试，也可以从[微软官网](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)安装 WebView2 再打开工坊。之后可以离线规划并导出图片，实时行情与市集查询需要联网。

顶部可选「简中」「繁中」或「EN」。点击联盟名称，单独选择「國際服」或「國服」行情。国际服玩家使用简中补丁时，行情仍选「國際服」。切换区服后，工坊会重算路线。两服的报价快照和手动单价分别保存。

### 比较通貨命中率

![选择三种 T3 以上抗性，查看连抽两条的命中分布和材料费](images/odds-zh.png)

在「目標詞綴」旁或「模擬做裝」里点「通貨命中率」。以空出两个後綴的位置为例，先点「清空」，再点「＋ 火、冰、雷抗性」。接受任一条时选「任一命中」，两条都要就选「至少 2 條」。选择「連抽 2 條」可以对比各档「崇高石」与「預兆」，每行显示恰好命中 0、1、2 条的概率和材料费。第二抽会排除首抽已占用的群组，重新计算权重。

- 只比较当前裝備上可用的操作。「單抽」包括各档「蛻變石」「增幅石」「富豪石」「崇高石」「混沌石」，以及能命中的已核对「精髓」或抗性转换。新命中按整池加权，搜索只控制候选列表。涉及「混沌石」时按每个移除分支加权。可在此窗口临时显示误删风险，不会修改制作保护设置。
- 「點金石」可试算四抽。已有匹配「催化劑」且「品質」为 20% 或 40% 的飾品，开启特殊试算后可比较「催化喜悅之兆」。特殊池只在可验证的范围内展示估算。查不到权重的结果不当成 0%。材料费按本次操作计算，未计重试或重做。模拟和规划都不能保证游戏中的实际结果。
- 点「套用目標並規劃」会替换当前目标，沿用原裝備和保留标记，按成品达标条件计算整条路线。任选可选最多 12 个互不冲突的常规候选，最多要求命中 7 条，仍受实际前綴、後綴容量限制。工坊默认接受所选階級或更高階級，勾「限此階」可只接受该階級。已有命中计入目标，达到门槛即可停手。要试固定顺序，请使用全部必需的目标。
- 「比較起手」可查看第一步不同通貨对后续整条路线的影响。切换到「模擬做裝」后，每次操作都可以打开「通貨命中率」重新比较。

### 从查价器进入工坊

复制查价器打开的官方市集搜索结果页完整网址，在工坊按 **Ctrl+V**。国际服一次最多显示 10 件。支持搜索码和 `?q=` 链接。搜索已失效时，请从查价器重新搜索。腾讯市集要求登录时，在已登录的网页复制单件装备文字，粘贴到弹窗并输入标价。工坊不会读取浏览器 Cookie。

| 操作 | 效果 |
|---|---|
| 「作為底材」 | 导入所选装备，标记要保留或换掉的「詞綴」。可以把标价用作重做单价。 |
| 「設為目標成品」 | 勾选想做出的「詞綴」。当前装备不兼容时，工坊会提示改用同名普通底材。 |
| 「直接比價」 | 比较所选挂单与期望制作费，保留当前工作区。区服或联盟不一致时暂停比价。 |

### 从游戏内导入

1. 在游戏中指向普通、魔法或稀有装备，按 **Ctrl+C**，切回 PSYPOE 按 **Ctrl+V**。核对底材、物品等級、实际数值与「破裂詞綴」。遇到重名或多个可能来源时，可尝试 **Ctrl+Alt+C** 的详细文本，也可以逐条选择。想先试手，可按 **F1** 载入「匕首」、满六条或「卡特拉的愁悵」范例。
2. 选择「保留」或「移除」。没设目标时只移除，不补空位。「不限」在「批次調整 → 進階設定」中。点「改成…」会限定同侧，前綴只显示前綴，後綴只显示後綴。原有同族存在更高階时，会先定位到等級允许的最高階。默认避开可能误删保留项的操作。若要尝试带风险的路线，可在「製作設定」中启用并查看误删概率。已锁定的「破裂詞綴」无法移除。
3. 按 **/** 搜索名称、ID、階級和标签，可以同时选中「火焰」「閃電」「異常狀態」等多个标签，筛选会取交集。默认接受更高階，勾选「限此階」可限定目标。被标记为「移除」的旧詞綴需要消失。
4. 在目标下方的「製作路線」对比「成功率最高」和「成本最低」。点步骤中的图标查通貨用途、价格和限制。点步骤名称或「分支圖」查看各个结果、权重和概率，选中游戏里的实际结果。一次消耗产生的多个结果会分开展示，费用只收一次。步骤不完整或误删保留项时，重新贴上真实装备再规划。
5. 在右侧切换「原裝」与「成品」。绿色数值来自导入，蓝绿色数值来自预览，可以切换上下限和中间值。放大后可查看各条标签。用「成品加工」估算额外材料，用「材料清單」导出分支步骤、平均用量与实际消耗。

手头已有特定通貨时，打开「比較起手」，输入名称或材料 ID，点「試用」。工坊会固定第一步，重算后续两条路线和预算。点「恢復自動比較」即回到自由选择。试用不会消耗材料，也不会写入装备存档。

### 从白装手动录入

选好底材，点「輸入已有詞綴」。填好第一条后，点「加入並繼續選擇」可以连续录入实值，最后一次确认。增删已有詞綴会根据底材的前綴和後綴容量自动调整稀有度。目標詞綴单独设置，不影响原装。若实物是只有一两条詞綴的稀有装备，点物品等級旁的铅笔即可手动指定。

### 锁词策略

从「已有詞綴」上方或「製作設定」进入。两种优化目标「成功率最高」和「成本最低」共用同一套保护条件。

| 策略 | 怎么选 |
| --- | --- |
| 自动最优 | 比较先用「破裂石」和直接制作的路线。旧存档默认使用这一项。 |
| 锁词优先 | 选一条已有詞綴作为核心。命中后才继续，锁错就停手。核心已经锁定时不会重复计费。 |
| 绝对保值 | 勾选要保留的詞綴。求解器排除已建模操作中任何可能移除它们的步骤，无安全路线就停手。 |

六条都可以破裂时，指定一条的首步命中率是 **16.67%**。标为「移除」的詞綴仍会参与抽取。后续材料只在命中后计费。输入重做底材价格，才能把锁错后重新购买的成本算进去。手动填写市集价格前，请确认挂单的核心已破裂。

### 从实际结果继续规划

![分支图中的节点标明费用、权重与后续成功率。右侧按实际结果选择下一步。](images/branches.png)

示意图使用内置范例。查看或导出分支时，已付费操作的后续抽取会标为「同次操作」。

## 自己做还是买

国际服可点右侧「查詢成品價格」核价。国服请在腾讯市集核对挂单后，在「市集比價」手动填入 C、E、D 标价。若搜不到可核实的挂单或服务限流，仍可点「市集搜尋」修改筛选和价格上限，或输入已核实的报价。

1. 工坊要求同底材、目标「詞綴」及保留项原階或更高階。国际服自动查价按价格排序、合并同一卖家，最多取前 10 件。工坊再核对文本、替换项及「汙染」状态。勾选「保留項已知數值完全相同」可进一步比对导入实值。
2. 只有核对通过的最低挂牌价才会参与自动比较。样本中位价只描述这些低价样品。市集显示的匹配总数可能包括无法确认的复合数值。5 分钟后需要重查。若挂牌差距过大、供应不足或权重未核实，先看提示和排除原因。
3. 第一件按已持有计算。未填匹配的重做单价时，制作只计材料。若要反复购入半成品，在比价页填入**相同起始装备**的单价，点击「重新規劃」。工坊会重新比较可用路线。
4. 点「用成品價試算達標率」可比较同样一笔预算下的成功率。只有一件可用时看「只用目前這一件」。另列的加工、交易所需「金幣」与旧装备残值不进入自动价差。

程序不会操作游戏、联系卖家或下单。打开市集后请核对实际数值和可购买状态。

## 底材与通貨

工作台围绕当前装备连续排列。点**装备图片或名称**打开「底材圖鑑」，点顶部**「通貨」**打开材料库。输入中英文名称，悬停或用 Tab 聚焦查看详情。底材、通貨和步骤图标已内置。共用图标的不同階通貨另标 Ⅱ、Ⅲ。裝備保留普通白、魔法蓝、稀有金三种双层边框和纹饰。偏好设置提供螢光綠、靛藍和暖橙三种深色配色、浅色主题与「放大底材圖示」。

### 暖橙配色与底材图鉴

![暖橙配色与放大的底材图示](images/portrait.png)

![按名称与等级浏览底材](images/bases.png)

## 符文与目标

以「卡特拉的愁悵」为例。选好「手套」后，点「符文詞綴」→「卡特拉的愁悵」→「火焰」，筛选相应的「衰敗」目标。确认实际的「插槽」状态。工坊会把需要的「巧匠石」和「符文」列在首步，已镶嵌的部分不重复计费。也可以先在「通貨」选择「解鎖詞綴的符文」，再反查适用底材。

![选定手套后查找能解锁目标的符文](images/runes.png)

六组「符文」提供 128 个不同的「詞綴」ID。按底材过滤后共有 771 条适用记录，采用 [Craft of Exile](https://beta.craftofexile.com/?game=poe2) 社区权重估算。可另行设置「瑟雷的凱旋」「阿斯垂德的創造」「傳承．瑟雷之握」调整上限。涉及转化、摧毁或改变「汙染」结果的特殊增幅只显示效果和材料费用。

## 行情与资料

桌面版**每次启动**会在后台更新所选区服的行情。国际服使用 [poe.ninja](https://poe.ninja/poe2)。国服当前赛季使用 [POE Currency Watch](https://poecurrency.top/api.html) 的 OCR 买一价，仅限个人非商业使用。来源缓存约一小时，每项采样时间可能不同。超过 24 小时、异常或单位不明的报价会被排除。
按 **F5**、**Ctrl+R** 或点击刷新按钮可立即重查。界面显示取得时间，更新后自动重算两种策略，原装备与目标会保留。切换 C（混沌石）、E（崇高石）、D（神聖石）只改变显示单位。工作台、材料库、材料详情和行情编辑器共用选择。输入单价后切换单位会换算草稿。D 和 C 的汇率始终以 E 编辑，避免循环定价。

网络失败时使用最近快照。部分分类失败会标明缺项，缺报价的操作不参与最低成本排行，可自行补价。同一联盟的手动价格优先使用。当前路线的试选分支可能在重算时重置，已确认的消耗保留当时报价。独立 HTML 副本支持快照与手动调价。

底材、詞綴、标签、配方与权重随应用版本更新。按 **F1 → 資料版本與涵蓋範圍** 查看当前底材、参考补丁、报价覆盖率和未核实项。最优路线限于已建模的操作、可用材料、限制及重试次数。特殊池与催化倍率需要单独启用。

## 本地工作区

| 快捷键 | 功能 |
|---|---|
| Ctrl+V / 斜杠 | 导入装备或市集搜索链接 / 搜索目标 |
| Ctrl+Z / Ctrl+Y | 撤销 / 重做 |
| Ctrl+S / Ctrl+O | 打开工作区 / 导入路线或备份 JSON |
| F5 / Ctrl+R | 更新行情并重算 |
| F1 / Esc | 快速入门 / 关闭当前面板 |

工作区支持搜索、置顶、保存副本和整批备份。导入备份前会显示新增与重复条数。备份包含已保存的装备、目标、选项和消耗记录。迁移电脑前请先保存正在编辑的装备，再备份。JSON 文件可能包含你保存的物品名与备注式存档名，分享前请自行检查。

桌面版数据保存在 `%LOCALAPPDATA%\PSYPOE`。可在偏好设置关闭还原上次装备、隐藏内置图示，或开启紧凑模式与内部标签。装备文本在本机解析。图片从内置包读取。行情请求使用公共联盟和材料分类。主动查价或粘贴市集搜索链接时，程序会向对应区服提交联盟、搜索码或网址内的筛选条件。程序不会向市集发送粘贴的装备原文、个人存档或物品自定义名称。原始挂单和手动试价不会写入 PSYPOE 存档。

![PSYPOE brand illustration with the project name beside a dagger](images/psypoe-brand.png)

## Data credits

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Path of Exile 2 and its game assets belong to their respective owners. [Credits, component sources and licenses](NOTICES.md)

这是独立的免费玩家工具。此仓库仅提供下载、使用说明和第三方许可。GitHub 自动生成的 Source code 压缩包只包含这些公开资料，使用工坊请下载 **PSYPOE.exe**。
