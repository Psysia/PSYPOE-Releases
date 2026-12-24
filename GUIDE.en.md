[Home](README.en.md)　·　[中文](GUIDE.md)　/　**English**

# PSYPOE user guide

[Download the app](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe) · [English tour · MP4](https://raw.githubusercontent.com/Psysia/PSYPOE-Releases/main/media/PSYPOE-Feature-Tour-EN.mp4) · [Release history](https://github.com/Psysia/PSYPOE-Releases/releases)

## Start with an item

Run **PSYPOE.exe** from a writable folder. The first launch needs internet access if WebView2 is missing. No GitHub account is required. Practice only changes your local copy of the item. Your in-game items and currency stay untouched.

1. Hover over an item in game and press **Ctrl+Alt+C**. Switch to PSYPOE and press **Ctrl+V**. You can also paste an official Trade2 search URL or choose a new base.
2. Check the item level, modifiers and locks. Hybrid rolls stay with their stats even when the lines change order. Use the advanced description to confirm ambiguous sources.
3. Choose **Keep** or **Remove**. Leave goals empty to open slots. Use **Change to…** to pick a replacement on the same side or press **/** to find a new goal.

## Plan a route

Keep protects a modifier during planning. Enable risky routes separately to compare outcomes that might lose it. If a modifier is optional, choose **Any** under **Manage → Advanced**.

- Compare the best chance on this item with the lowest expected cost. Both use the allowed materials, budget and retry limit.
- Open a step to see its branches. Select what actually rolled to continue. Paste your item again if that outcome is missing.
- Add the base price and the number of attempts to your budget. Search Trade with the same goals. Check verified listings and any conditions the search could not express. Listing prices are asking prices.

## Practice and compare odds

Choose currency and Omens on the Bench. The pool on the right shows eligible results and their weights. Searching filters the display. **Multi-select** lets you test **Any**, **All** or **At least** a chosen number, then compare recipes. Several tiers of the same modifier count once.

For example, select Fire, Cold and Lightning Resistance, then choose **Any** if one resistance is enough. Switch to **At least 2** to require two. Check the number of rolls and available slots.

**Directional Catalyst rolls** — Apply a Catalyst to a ring or amulet. Arm Omen of Catalysing Exaltation together with Sinistral Exaltation for prefixes or Dextral Exaltation for suffixes, then use an Exalted Orb. This spends quality to favour matching tags. Other modifiers can still roll. The simulator estimates 20% and 40% quality. Enable the comparison under **Crafting options** for automatic planning.

In **Stash**, right-click an Omen to arm it. A red frame means it is active. Right-click currency and left-click the center item. Hold **Shift** to repeat, press **Esc** to put it down or hold **Alt** over the item for details. Start with a normal or exceptional base, or bring your current item from Plan.

**Combine Omens.** For a Chaos Orb, choose a side and add Omen of Whittling. For Essence and Alloy exchanges, a Crystallisation Omen controls which side loses a modifier. Compare checks both directions for safe rolls. Compatible Omens stay armed across grades and modes.

**Desecration and rerolls.** A Jawbone can offer regular modifiers on Sceptres. Enable special-pool estimates to compare this route when one more hit will finish the item. On eligible weapons and jewellery, combine a side, a Lich and Omen of Abyssal Echoes. A replaceable Mark of the Abyssal Lord fixes the side. Before revealing, compare first-round odds with the cumulative chance after one reroll. Only a reroll you use is charged. Side and Lich priority estimates follow community findings.

## Special modifiers

Search by material name in **Add goal**, or filter by Essence or Liquid Emotion to see outcomes on the current base. For example, search for Greater Essence of Battle on a Trap to find Accuracy Rating. A modifier shared with the regular pool counts only once.

| Goal | Where to look |
|---|---|
| Double projectiles on a dagger | At item level 65 or higher, search for **double projectiles** under **Modifier weights → Desecrated**. This prefix cannot roll with an ordinary Exalted Orb. The 15–25% refers to the skill effect. |
| See reveal options | Under Abyss, choose a compatible material. Keep the green slot unrevealed while crafting or choose an option at the Well of Souls. Enable special pool estimates in crafting settings to plan with unverified weights. |
| Minion cooldown recovery on a ring | Search for **Minions Cooldown** under **Add goal**. **Auto** keeps a matching birth craft if present. Otherwise, try an Altered Collarbone on a rare ring and reveal the result. |
| Find birth-only modifiers | Open the Genesis Tree for a ring, belt or amulet. Birth-only modifiers must come with the base. |
| Convert a resistance | Select a Flux and check eligible modifiers and locks. Previewing a removal branch leaves the roll random. |
| Target a modifier | Materials that need a target show eligible modifiers. You can place marks first and resolve them together at the Reforging Bench. |
| Bloodforging and Essence of the Breach | On a rare ring or amulet of item level 72 or higher, reforge the Bloodmark first. The essence preserves fractures and needs a removable modifier and a free crafted slot. |
| Fracturing Orb | At least four modifiers must be eligible. Revealed and unrevealed Desecrated modifiers are excluded. |
| Add a Rune effect | Check base, sockets and activation requirements. A seventh modifier requires a compatible extra slot. |

## Track costs and save work

Use **Start tracking** to record materials at their price when spent. Undo reverses the matching entry. Restoring the starting item keeps the bill. Return to Plan to continue with your current item.

Use **Ctrl+Z / Ctrl+Y** to undo or redo. **Ctrl+S** opens Workspace. Save the current item before exporting a backup, especially before changing computers. **Ctrl+O** imports a route or backup. Check item and save names before sharing JSON.

## Updates, prices and privacy

- The app checks for updates on launch. **Update & restart** can skip intermediate versions. Changes appear once after upgrading. Press **F1** to revisit them. For manual updates, close the app before replacing the EXE.
- **F1 → Download acceleration** enables automatic route switching. GitHub is the default. Relays can see your IP and the public download URL. Availability varies. All routes require signature and file verification.
- **F5 / Ctrl+R** refreshes prices. International prices come from [poe.ninja](https://poe.ninja/poe2). The China realm uses OCR best bids from [POE Currency Watch](https://poecurrency.top/api.html), for personal noncommercial use. Fill missing quotes manually or use the latest cached snapshot offline.
- The desktop app stores data under `%LOCALAPPDATA%\PSYPOE` and parses item text locally. Trade searches and pasted Trade2 links send the realm, league and filters or search ID. Press **F1** to check data coverage. Special pools and community weights are estimates.

[Credits, licenses and component sources](NOTICES.md) · [Home](README.en.md)
