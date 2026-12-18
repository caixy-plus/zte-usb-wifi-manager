<div align="center">

<h1>ZTE USB WiFi Manager</h1>

<p><strong>OpenWrt Smart-Charging Manager &amp; LuCI App for ZTE U30 Pro</strong></p>

<p>Automatically switches the ZTE U30 Pro native power-supply mode by battery threshold with hysteresis protection, read-only telemetry, and strict unidirectional rpcd isolation.</p>

<p>
  <a href="https://github.com/caixy-plus/zte-usb-wifi-manager/releases"><img src="https://img.shields.io/github/v/release/caixy-plus/zte-usb-wifi-manager?include_prereleases&style=flat-square&label=Release&color=blue" alt="Latest Prerelease" /></a>
  <img src="https://img.shields.io/badge/OpenWrt-24.10_%7C_25.12-00B5E2?style=flat-square" alt="OpenWrt 24.10 | 25.12" />
  <img src="https://img.shields.io/badge/Target-ZTE_U30_Pro-7c3aed?style=flat-square" alt="ZTE U30 Pro" />
  <a href="LICENSE"><img src="https://img.shields.io/github/license/caixy-plus/zte-usb-wifi-manager?style=flat-square&label=License" alt="MIT License" /></a>
</p>

<p>
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a>
</p>

<p>
  <a href="#highlights">Highlights</a> ·
  <a href="#download--install">Download</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#smart-charging-policy--safety">Policy &amp; Safety</a> ·
  <a href="#for-developers">For Developers</a>
</p>

</div>

---

## Highlights

- **Focused ZTE U30 Pro Scope (`access_profile=charge_v1`)** — Automatically toggles native `power_supply_mode`, shows read-only device/battery/cellular/USB uplink status, links to the native admin page, and manages the local device login password (U25S is out of scope; cellular/Wi-Fi/SMS/reboot/USB VBUS cuts are intentionally excluded).
- **Hysteresis Smart-Charging Loop** — Polls every `30s` by default (`low=30%`, `high=80%`, `300s` write-failure cooldown) and holds current state whenever readings are untrusted to avoid relay thrashing.
- **Unidirectional `daemon → rpcd → LuCI` Architecture** — `zte-usb-wifi-managerd` writes atomic snapshots to `/var/run/zte-usb-wifi-manager/status.json`; `rpcd` and LuCI never invoke device HTTP endpoints or raw shells directly.
- **Zero-Binary Architecture-Independent Packages** — Pure OpenWrt POSIX Shell / BusyBox `ash` (`uci`, `ubus`, `procd`, `curl`, `jsonfilter`) packaged as `.apk` (OpenWrt 25.12.5) and `.ipk` (OpenWrt 24.10.7).
- **Hardware-Verified Baseline** — Tested at **backend r40 / LuCI r15** on OpenWrt 25.12.5 against U30 Pro firmware `U30ProV1.0.0B23` with bidirectional `charge ↔ direct power` transitions while keeping `eth2` and default routes online (~2.3 MB RSS in 45-min reference observation).

---

## Download & Install

Prebuilt `.apk` and `.ipk` packages with `build-manifest.json` and `SHA256SUMS` are published on [GitHub Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases):

| OpenWrt Version | Package Format | Packages | Download |
| :--- | :--- | :--- | :--- |
| **OpenWrt 25.12.5** | `.apk` (all) | `zte-usb-wifi-manager` + `luci-app-zte-usb-wifi-manager` | [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases) |
| **OpenWrt 24.10.7** | `.ipk` (all) | `zte-usb-wifi-manager` + `luci-app-zte-usb-wifi-manager` | [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases) |
| **Verification** | Checksums | `SHA256SUMS` + `build-manifest.json` | [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases) |

> [!NOTE]
> Smart charging only modifies the U30 Pro internal `power_supply_mode` — it never cuts USB VBUS power or disconnects the USB data interface (`eth2`).

---

## Quick Start

1. **Verify checksums** against `SHA256SUMS` and confirm `source_commit` in `build-manifest.json`.
2. **Install packages on OpenWrt**:
   - **OpenWrt 25.12.5**:
     ```sh
     apk add --allow-untrusted \
         /tmp/zte-usb-wifi-manager-*.apk \
         /tmp/luci-app-zte-usb-wifi-manager-*.apk
     ```
   - **OpenWrt 24.10.7**:
     ```sh
     opkg install \
         /tmp/zte-usb-wifi-manager_*.ipk \
         /tmp/luci-app-zte-usb-wifi-manager_*.ipk
     ```
3. **Enable and start services**:
   ```sh
   /etc/init.d/zte-usb-wifi-manager enable
   /etc/init.d/zte-usb-wifi-manager restart
   /etc/init.d/rpcd restart
   ```
4. **Configure in LuCI** — Open **Services → ZTE Smart Charging** (`设备` / `智能充电` / `日志` tabs) and save your U30 Pro admin password on the **Device** tab.

---

## Smart Charging Policy & Safety

| Battery Level | Policy Action |
| :--- | :--- |
| `battery <= low` | Disable direct supply; switch to battery charging |
| `low < battery < high` | Hysteresis band — keep current mode without writing to device |
| `battery >= high` | Enable direct supply; stop charging battery |

- **Strict Write Allowlist**: Only `POWER_SUPPLY_SETTING` / `power_supply_mode` is writable, triggered exclusively by the enabled smart-charging loop (no manual force buttons in LuCI).
- **Dynamic `AD` Derivation**: Before each write, the backend fetches fresh `wa_inner_version`, `cr_version`, and `RD` and computes uppercase hex `SHA256(SHA256(wa_inner_version + cr_version) + RD)`.
- **Credential Isolation**: The U30 Pro password resides strictly on the router in root-owned `0600` `/etc/zte-usb-wifi-manager/credentials` — never echoed to browsers or logged.

---

## For Developers

See [docs/validation/github-packages-and-qemu.md](docs/validation/github-packages-and-qemu.md) for package verification and QEMU testing workflows.

<details>
<summary><b>Default UCI Configuration (`/etc/config/zte-usb-wifi-manager`)</b></summary>

| UCI Key | Default | Description |
| :--- | ---: | :--- |
| `main.enabled` | `1` | Enable backend polling loop |
| `main.write_enabled` | `1` | Global device write switch |
| `main.access_profile` | `charge_v1` | Fixed product access profile |
| `main.poll_interval` | `30` | Poll interval in seconds |
| `writes.set_power_supply_mode_enabled` | `1` | Smart-charging write gate |
| `zte.host` | `192.168.0.1` | U30 Pro management host |
| `zte.interface` | `usbwan` | OpenWrt netifd interface |
| `zte.netdev` | `eth2` | USB network device |
| `zte.adapter` | `auto` | Default `adapter=auto` — loads `zte_u30` only after exact U30 Pro USB identification（默认 `adapter=auto`，仅在 USB 身份精确识别为 U30 Pro 后加载） |
| `charging.enabled` | `1` | Enable smart-charging policy |
| `charging.low_percent` | `30` | Low battery threshold (%) |
| `charging.high_percent` | `80` | High battery threshold (%) |
| `charging.retry_seconds` | `300` | Cooldown after write failure (seconds) |

</details>

<details>
<summary><b>Project Structure &amp; Test Suite</b></summary>

```text
zte-usb-wifi-manager/
├── package/zte-usb-wifi-manager/   # Backend procd daemon & rpcd service
├── luci-app-zte-usb-wifi-manager/  # LuCI frontend & ACL/menu definitions
├── tests/                          # POSIX Shell, Node.js & Python test suites
├── scripts/                        # Build & verification scripts
└── docs/                           # Design specs, plans & hardware validation logs
```

```sh
make test    # Regression, syntax, JSON & sensitive-data scans
make lint    # ShellCheck across all scripts
make check   # Run test + lint
```

</details>

---

## Community & License

- Feedback, bug reports, and ideas: [GitHub Issues](https://github.com/caixy-plus/zte-usb-wifi-manager/issues) · [Releases](https://github.com/caixy-plus/zte-usb-wifi-manager/releases)
- Pull requests are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and run `make check` before submitting.

Licensed under the [MIT License](LICENSE).
