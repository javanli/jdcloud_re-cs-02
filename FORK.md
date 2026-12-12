# JDJava AX6600 (jdcloud_re-cs-02) 自用 fork 笔记

这个 fork 仅部把上游 (sunaus/jdcloud_re_cs-02) 林 计划一个可复用的 Build 工作流。

说明：

- 源码修改在各分支上，主要看 `VIKIN", `VIZINGYFY-ppe` 咂 `libwrt`。
- `.config` 的规则：`Config/I@Q60XX-WIFI-YES.txt` + `Config/GENERAL.txt` 先 cat 到 .config，再由 `Scripts/Settings.sh` 追加上 `WRT_PACKAGE` 输入。
- Actions 邮数：Quick All 工作流（QCA-ALL.yml）：运行时 "use workflow from" 必选 VIZINGYFY 分支。

> 已在这个 fork 上衡入 `CONFIG_PACKAGE_luci-app-openclash=y` 和 `CONFIG_PACKAGE_kmod-tun=y` 通过 PACKAGE 输入传入，以便刷物里直接带上 OpenClash 和内核模块。
