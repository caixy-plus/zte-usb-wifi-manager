<div align="center">

<h1>ZTE USB WiFi Manager</h1>

<p><strong>面向 OpenWrt 的中兴 U30 Pro 智能充电管理器与 LuCI 插件</strong></p>

<p>依据电池电量阈值与滞回区间自动切换 U30 Pro 原生供电模式，提供只读设备/网络摘要与单向隔离的 rpcd / LuCI 架构。</p>

<p>
  <a href="https://github.com/caixy-plus/zte-usb-wifi-manager/releases"><img src="https://img.shields.io/github/v/release/caixy-plus/zte-usb-wifi-manager?include_prereleases&style=flat-square&label=Release&color=blue" alt="Latest Prerelease" /></a>
  <img src="https://img.shields.io/badge/OpenWrt-24.10_%7C_25.12-00B5E2?style=flat-square" alt="OpenWrt 24.10 | 25.12" />
  <img src="https://img.shields.io/badge/Target-ZTE_U30_Pro-7c3aed?style=flat-square" alt="ZTE U30 Pro" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/zte-usb-wifi-manager?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <a href="README.md">English</a> ·
  <strong>简体中文</strong>
</p>

<p>
  <a href="#核心亮点">核心亮点</a> ·
  <a href="#下载与安装">下载与安装</a> ·
  <a href="#快速上手">快速上手</a> ·
  <a href="#智能充电与安全边界">策略与安全</a> ·
  <a href="#开发者参考">开发者参考</a>
</p>

</div>

---

## 核心亮点

- **聚焦 U30 Pro 智能充电产品面（`access_profile=charge_v1`）** — 自动切换 U30 Pro 原生 `power_supply_mode`、只读展示设备/电池/蜂窝与 USB 上联摘要、提供原生管理页入口并本地保管设备登录密码（U25S 与移动网络/Wi-Fi/短信/重启/USB 断电控制均不在当前产品面内）。
- **滞回区间防频繁切换** — 默认每 `30` 秒轮询一次（默认阈值 `30 / 80`，失败冷却 `300` 秒）；状态不可信时保持现状绝不盲目写入。
- **单向 `daemon → rpcd → LuCI` 数据流** — `zte-usb-wifi-managerd` 将状态快照原子写入 `/var/run/zte-usb-wifi-manager/status.json`，`rpcd` 与 LuCI 页面不直接执行设备访问或裸 Shell。
- **架构无关纯 Shell 软件包** — 基于 OpenWrt POSIX Shell / BusyBox `ash`（`uci`、`ubus`、`procd`、`curl`、`jsonfilter`），分别产出 OpenWrt 25.12.5 `.apk` 与 OpenWrt 24.10.7 `.ipk`。
- **真机实测基线** — 当前基线 **backend r40 / LuCI r15** 已在 OpenWrt 25.12.5 + U30 Pro 固件 `U30ProV1.0.0B23` 真机完成双向供电切换验证，`eth2` 与默认路由全程稳定（45 分钟参考观测常驻内存约 2.3 MB）。

---

## 下载与安装

预编译 `.apk` 与 `.ipk` 安装包连同 `build-manifest.json` 和 `SHA256SUMS` 均发布在 [GitHub Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases)：

| OpenWrt 版本 | 包格式 | 安装包内容 | 下载入口 |
| :--- | :--- | :--- | :--- |
| **OpenWrt 25.12.5** | `.apk`（架构无关） | `zte-usb-wifi-manager` + `luci-app-zte-usb-wifi-manager` | [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases) |
| **OpenWrt 24.10.7** | `.ipk`（架构无关） | `zte-usb-wifi-manager` + `luci-app-zte-usb-wifi-manager` | [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases) |
| **完整性校验** | 校验与构建清单 | `SHA256SUMS` + `build-manifest.json` | [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases) |

> [!NOTE]
> 智能充电仅修改 U30 Pro 内部 `power_supply_mode` 供电策略，绝不会关闭 USB VBUS 供电或主动断开 USB 数据连接（`eth2`）。

---

## 快速上手

1. **校验下载产物**：先核对目录中的 `SHA256SUMS`，并确认 `build-manifest.json` 中的 `source_commit`。
2. **安装软件与 LuCI 包**：
   - **OpenWrt 25.12.5**：
     ```sh
     apk add --allow-untrusted \
         /tmp/zte-usb-wifi-manager-*.apk \
         /tmp/luci-app-zte-usb-wifi-manager-*.apk
     ```
   - **OpenWrt 24.10.7**：
     ```sh
     opkg install \
         /tmp/zte-usb-wifi-manager_*.ipk \
         /tmp/luci-app-zte-usb-wifi-manager_*.ipk
     ```
3. **启用守护进程并重载 rpcd**：
   ```sh
   /etc/init.d/zte-usb-wifi-manager enable
   /etc/init.d/zte-usb-wifi-manager restart
   /etc/init.d/rpcd restart
   ```
4. **打开 LuCI 页面**：进入「**服务 → 中兴智能充电**」（含**设备 / 智能充电 / 日志**三页签），在**设备**页保存 U30 Pro 网页管理密码即可。

---

## 智能充电与安全边界

| 电池电量 | 策略动作 |
| :--- | :--- |
| `battery <= low` | 关闭直供，切换为电池充电 |
| `low < battery < high` | 滞回保持区间，不向设备下发写入 |
| `battery >= high` | 打开电源直供，停止给电池充电 |

- **唯一写入接口白名单**：仅允许由启用的智能充电策略写入 `POWER_SUPPLY_SETTING` / `power_supply_mode`，LuCI 不暴露手工强切按钮。
- **动态 `AD` 摘要派生**：每次写入前实时拉取 `wa_inner_version`、`cr_version` 与 `RD`，按大写十六进制计算 `SHA256(SHA256(wa_inner_version + cr_version) + RD)`。
- **凭据最小暴露**：设备管理密码保存在 root 所有的 `0600` 权限 `/etc/zte-usb-wifi-manager/credentials`，绝不写入快照、事件日志或回显给浏览器。

---

## 开发者参考

完整构建与 QEMU 验证流程见 [docs/validation/github-packages-and-qemu.md](docs/validation/github-packages-and-qemu.md)。

<details>
<summary><b>默认 UCI 配置（`/etc/config/zte-usb-wifi-manager`）</b></summary>

| UCI 配置项 | 默认值 | 说明 |
| :--- | ---: | :--- |
| `main.enabled` | `1` | 启动后端轮询 |
| `main.write_enabled` | `1` | 全局设备写入总开关 |
| `main.access_profile` | `charge_v1` | 固定产品访问配置 |
| `main.poll_interval` | `30` | 轮询周期（秒） |
| `writes.set_power_supply_mode_enabled` | `1` | 智能充电写入门控 |
| `zte.host` | `192.168.0.1` | U30 Pro 管理地址 |
| `zte.interface` | `usbwan` | netifd 接口名 |
| `zte.netdev` | `eth2` | USB 数据网卡 |
| `zte.adapter` | `auto` | 仍须通过 USB 身份识别为 U30 Pro |
| `charging.enabled` | `1` | 启用智能充电 |
| `charging.low_percent` | `30` | 低电量阈值（%） |
| `charging.high_percent` | `80` | 高电量阈值（%） |
| `charging.retry_seconds` | `300` | 写入失败冷却时间（秒） |

</details>

<details>
<summary><b>目录结构与验证命令</b></summary>

```text
zte-usb-wifi-manager/
├── package/zte-usb-wifi-manager/   # 后端 procd 守护进程与 rpcd 服务
├── luci-app-zte-usb-wifi-manager/  # LuCI 前端、菜单与 ACL 定义
├── tests/                          # POSIX Shell、Node.js 与 Python 回归测试集
├── scripts/                        # 打包与校验脚本
└── docs/                           # 设计文档、计划与真机验证记录
```

```sh
make test    # 回归、语法、JSON 与敏感信息扫描
make lint    # ShellCheck 静态检查
make check   # 执行 test + lint
```

</details>

---

## 社区与开源协议

- 问题反馈与功能建议：[GitHub Issues](https://github.com/caixy-plus/zte-usb-wifi-manager/issues) · [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases)
- 欢迎通过 Issue 和 Pull Request 参与贡献；提交前请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 并确认 `make check` 通过。

基于 [MIT License](LICENSE) 开源。
