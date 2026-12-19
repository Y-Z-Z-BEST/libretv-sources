# LibreTV 源订阅（可用源）

2026-12-19 直连测活后只保留当前可用的源（合并去重自 16 个社区 LibreTV 源清单）。

- 点播源（Apple CMS 采集站）：**63** 个
- 直播源（M3U）：**35** 个

## 订阅地址（LibreTV：设置 → 源管理 → 数据源订阅）

- 点播：https://cdn.jsdelivr.net/gh/Y-Z-Z-BEST/libretv-sources@main/sources-1.json
- 直播：https://cdn.jsdelivr.net/gh/Y-Z-Z-BEST/libretv-sources@main/live.json

（jsDelivr 镜像；直连 raw.githubusercontent.com 在当前网络经常超时，故用镜像。）

> 第三方采集站/直播源可用性变化很快，失效可在 LibreTV 里批量“源测试”再筛一次。