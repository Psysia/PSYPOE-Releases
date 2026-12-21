# Credits and component sources · 署名和组件源码

PSYPOE is a free, independent fan tool for Path of Exile 2. This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Game names, text, data, artwork and trademarks belong to Grinding Gear Games and their respective owners. The project does not grant rights to reuse third-party assets.

## Standalone trade helper

Based on poe2brain by lifan-builds (https://github.com/lifan-builds/poe2brain)

On 2026-12-21 PSYPOE packaged a subset of poe2brain 0.10.0 with its own command-line adapter for the independent Trade2 helper. The helper runs as a separate process. This distribution includes the original sources of the selected modules and the adapter in the executable, along with the associated data and attribution. The helper and adapter are provided under [GPL-3.0-only](notices/poe2brain-license.txt) with [additional Section 7 terms](notices/poe2brain.md). The exported directory also contains the Exiled Exchange 2 notice and the applicable trademark terms.

To extract the exact helper sources and dependencies list without starting the workshop, run this in PowerShell next to the [downloaded EXE](https://github.com/Psysia/PSYPOE-Releases/releases/latest/download/PSYPOE.exe). Use a new destination name. Extraction does not require a login, Python or a network connection. The included README explains how to run the helper separately.

独立市集查询组件、对应适配器的源码及许可已包含在每个版本的 EXE 内。在程序所在文件夹打开 PowerShell，执行下方命令即可离线导出。目标目录必须尚不存在。导出的 README 包含独立运行方法。正常使用工坊无需执行此命令。

```powershell
.\PSYPOE.exe --export-provider-sources TradeSources
```

The bundled CPython runtime is from [python-build-standalone](https://github.com/astral-sh/python-build-standalone) and carries the [Python license](https://docs.python.org/3.12/license.html). The distribution includes its runtime notices and licenses for selected dependencies.

## Data and art

- [poe2brain](https://github.com/lifan-builds/poe2brain) supplied source records for a reduced, translated catalog. [PoE2 Foundry](notices/foundry.txt) supplied item illustrations and additional cross-checks. [Path of Building 2](https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2) supplied additional item details and localization.
- [PoE2DB](https://poe2db.tw/tw/Modifiers) supplied modifier tables, tag names, item references, Traditional Chinese terminology and item images. [Craft of Exile](https://beta.craftofexile.com/?game=poe2) supplied community weight estimates. The probabilities shown apply only to the modeled outcomes.
- [OpenCC](https://github.com/BYVoid/OpenCC) supplies the offline Simplified Chinese conversion dictionaries. See the [license and dictionary credits](notices/opencc.txt). PSYPOE also adapts item names and modifier templates from poe2brain 0.10.0 to recognize copied equipment.
- [POE Currency Watch](https://poecurrency.top/api.html) supplies OCR buy quotes for the China market for personal, non-commercial use. Its hourly cache can contain items sampled at different times. [Tencent Trade2](https://poe.game.qq.com/trade2/search/poe2) may require sign-in.
- [poe.ninja](https://poe.ninja/poe2) supplies Global exchange quotes. [Trade2](https://www.pathofexile.com/trade2) supplies listing and filter data. Check the league, timestamp and individual item before trading. No orders are placed by the workshop.

## Windows and update components

The app uses the [Microsoft WebView2 Evergreen Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) and includes Microsoft's unmodified Evergreen Bootstrapper. Microsoft's terms apply. See the [desktop dependency notices](notices/webview2-dependencies.txt) and [updater dependency notices](notices/update-dependencies.txt).

The updater verifies the publisher signature and digest of the EXE before replacing it. Windows Authenticode signing is separate. To check a manual download, compare the output below with the release's `SHA256SUMS.txt`.

```powershell
Get-FileHash -Algorithm SHA256 .\PSYPOE.exe
```
