# LibreTV 全量源订阅

由多个社区 LibreTV 源清单合并、去重、测活后生成（2026-12-19，直连测速）。

- 点播源（Apple CMS 采集站）：**194** 个（已剔除 11 个 isAdult 标记的源）——直连实测 66 个当时可返回数据
- 直播源（M3U）：**45** 个 ——直连实测 38 个可解析出 #EXTM3U

## 订阅地址（LibreTV：设置 → 源管理 → 数据源订阅）

- 点播 A（100 条）：https://raw.githubusercontent.com/Y-Z-Z-BEST/libretv-sources/main/sources-1.json
- 点播 B（94 条）：https://raw.githubusercontent.com/Y-Z-Z-BEST/libretv-sources/main/sources-2.json
- 直播（45 条）：https://raw.githubusercontent.com/Y-Z-Z-BEST/libretv-sources/main/live.json
- 全量合并（人工查看用，194+45）：https://raw.githubusercontent.com/Y-Z-Z-BEST/libretv-sources/main/merged.json

LibreTV 单份订阅最多导入 100 个点播源 / 50 个直播源，所以点播拆成两份。

## 来源仓库

- haojun19980728-prog/libretv-source-list
- ljfbin2/tv-sources
- rss1126/libretv-sources
- erxuw196/libretv-sources
- Alexxu845/libretv-sources
- loloshilele/libretv-sources
- RareTone/libretv-sources
- hthyeah/libretv-sources
- e915779-rgb/libretv-sources
- PacteraSunChao/libretv-sources
- gogo-jinxi/libretv-sources
- Crest10086/libretv-sources
- samling-jackyjyo/libretv-sources
- lurenXYN/libretv-sources
- jkMasterBell/libretv-sources
- Biita/LibreTV_SourceList

> 这些源均为第三方采集站/直播源，内容版权归原站，可用性随站点变化；失效可在 LibreTV 里点“源测试”批量探活。