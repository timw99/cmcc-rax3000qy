# RAX3000Q / RAX3000QY · OpenWrt 官方主线轨道 A

本仓库只保留 **轨道 A：官方 OpenWrt main + qualcommax/ipq50xx + cmcc_rax3000q**。
面向 CMCC RAX3000Q / RAX3000QY，使用 GitHub Actions 编译。

> 本项目不包含校园网/运营商网页认证（Portal）服务。正常 WAN PPPoE/DHCP 上网不依赖 Portal。

## 方案原则

- 源码：https://github.com/openwrt/openwrt，默认 main 最新提交；可通过 Actions 的 `ref` 固定提交。
- Wi-Fi：完整保留原项目 `official/scripts/enable-wifi.py`，通过向设备 DTS 末尾追加 overlay，将识别出的无线节点 `status` 设为 `okay`。
- Wi-Fi 补丁失败：工作流立即失败，避免产出无线仍关闭的固件。
- 包管理：OpenWrt main/snapshot 使用 apk；不额外选择 kmod，避免改变内核 vermagic。
- 默认功能：LuCI 中文、IPv6、PPPoE、网络诊断工具、MAC 工具、软件 flow offloading。
- 不包含：OpenNDS、Portal、QSDK/NSS、Docker、Passwall。

## 目录

```text
.github/workflows/build-official.yml
official/config.seed
official/scripts/enable-wifi.py
common/files/etc/uci-defaults/99-rax3000q-defaults
common/files/usr/sbin/rax-mac
docs/刷机教程.md
docs/路线对比与选型.md