# OpenWrt for Orange Pi R2S (SpacemiT K1)

*[English](#english) | [Русский](#русский)*

---

<a name="english"></a>
## English

OpenWrt firmware for the **Orange Pi R2S (SpacemiT K1, RISC-V)**, built with GitHub Actions from the upstream source plus the small set of changes stored in this repository (the OpenWrt source tree itself is not included).

Base: the upstream-bound target from [openwrt/openwrt#23231](https://github.com/openwrt/openwrt/pull/23231) (`spacemit/k1`, author dhewg), branch `spacemit` of [dhewg/openwrt](https://github.com/dhewg/openwrt). It replaces the earlier vendor-tree fork ([Barma-Gloot/immortalwrt-orangepi-r2s](https://github.com/Barma-Gloot/immortalwrt-orangepi-r2s)).

### Image

- **Kernel:** Linux 6.18.66, profile *Generic*, erofs root, `ROOTFS_PARTSIZE=1024`
- **Package manager:** `apk`
- **LuCI:** English
- **Included:** Nikki dependencies (`kmod-tun`, nft-tproxy/socket, inet-diag, dummy, `ip-full`, `kmod`, `conntrack`), samba4, p910nd, `kmod-usb-printer`, `wget-ssl`, `kmod-r8169`
- **Not included:** Nikki/mihomo themselves (installed later from the online feed), `fix-ip-symlink`

### Repository contents

| File | Purpose |
|---|---|
| `base-commit.txt` | Exact upstream commit to build (`dd132ee244098f7ef15af61ea1e1f84e55f730aa`) |
| `local-changes.patch` | Kernel config fixes: `CONFIG_IP_MULTIPLE_TABLES=y` (needed for IPv4 policy routing / TPROXY), `CONFIG_NF_CONNTRACK_PROCFS=y` (diagnostics) |
| `diffconfig.txt` | Selected packages and options (output of `scripts/diffconfig.sh`) |
| `feeds-pins.txt` | Pinned commits of the `luci`, `packages`, `routing`, `telephony`, `video` feeds |
| `files/` | Overlay copied into the image: `etc/config/network` |
| `.github/workflows/build.yml` | Build workflow (manual run) |

### Network port layout

| Interface | Physical location | Speed | Role |
|---|---|---|---|
| eth0 | 1GbE port | GbE | **WAN** (DHCP) |
| eth1 | 1GbE port | GbE | LAN (bridged, `br-lan`) |
| eth2 | 2.5GbE port | 2.5GbE | LAN (bridged, `br-lan`) |
| eth3 | 2.5GbE port, closest to power connector | 2.5GbE | LAN (bridged, `br-lan`) |

### Default settings

- **LAN IP address:** `192.168.0.1`
- **Username:** `root`
- **Password:** *(set on first login)*
- **LuCI language:** English

### Flashing (eMMC)

The image was flashed from an Ubuntu PC: RAM-boot over `fastboot`, then `update-bootloader.sh -e`, then writing `emmc.img`. See the upstream PR for the bootloader tooling. Later updates can be done with sysupgrade.

### Credits

- [OpenWrt](https://openwrt.org) and PR [#23231](https://github.com/openwrt/openwrt/pull/23231) by dhewg
- [Nikki](https://github.com/nikkinikki-org/OpenWrt-nikki) / [mihomo](https://github.com/MetaCubeX/mihomo)
- [naizhao/immortalwrt-orangepi-r2s](https://github.com/naizhao/immortalwrt-orangepi-r2s) — the earlier vendor-tree port

---

<a name="русский"></a>
## Русский

Прошивка OpenWrt для **Orange Pi R2S (SpacemiT K1, RISC-V)**, собираемая в GitHub Actions из исходников апстрима с небольшим набором изменений, которые хранятся в этом репозитории (само дерево исходников OpenWrt в него не входит).

База: таргет `spacemit/k1` из [openwrt/openwrt#23231](https://github.com/openwrt/openwrt/pull/23231) (автор dhewg), ветка `spacemit` репозитория [dhewg/openwrt](https://github.com/dhewg/openwrt). Заменяет прежний форк на вендорском дереве ([Barma-Gloot/immortalwrt-orangepi-r2s](https://github.com/Barma-Gloot/immortalwrt-orangepi-r2s)).

### Образ

- **Ядро:** Linux 6.18.66, профиль *Generic*, корень erofs, `ROOTFS_PARTSIZE=1024`
- **Менеджер пакетов:** `apk`
- **LuCI:** английский
- **Включено:** зависимости Nikki (`kmod-tun`, nft-tproxy/socket, inet-diag, dummy, `ip-full`, `kmod`, `conntrack`), samba4, p910nd, `kmod-usb-printer`, `wget-ssl`, `kmod-r8169`
- **Не включено:** сами Nikki/mihomo (ставятся позже из онлайн-фида), `fix-ip-symlink`

### Состав репозитория

| Файл | Назначение |
|---|---|
| `base-commit.txt` | Точный коммит апстрима для сборки (`dd132ee244098f7ef15af61ea1e1f84e55f730aa`) |
| `local-changes.patch` | Правки конфига ядра: `CONFIG_IP_MULTIPLE_TABLES=y` (нужно для policy routing IPv4 / TPROXY), `CONFIG_NF_CONNTRACK_PROCFS=y` (диагностика) |
| `diffconfig.txt` | Выбранные пакеты и опции (вывод `scripts/diffconfig.sh`) |
| `feeds-pins.txt` | Зафиксированные коммиты фидов `luci`, `packages`, `routing`, `telephony`, `video` |
| `files/` | Оверлей, копируемый в образ: `etc/config/network` |
| `.github/workflows/build.yml` | Workflow сборки (ручной запуск) |

### Раскладка сетевых портов

| Интерфейс | Физическое расположение | Скорость | Роль |
|---|---|---|---|
| eth0 | порт 1GbE | GbE | **WAN** (DHCP) |
| eth1 | порт 1GbE | GbE | LAN (бридж `br-lan`) |
| eth2 | порт 2.5GbE | 2.5GbE | LAN (бридж `br-lan`) |
| eth3 | порт 2.5GbE, ближайший к разъёму питания | 2.5GbE | LAN (бридж `br-lan`) |

### Настройки по умолчанию

- **IP-адрес LAN:** `192.168.0.1`
- **Логин:** `root`
- **Пароль:** *(задаётся при первом входе)*
- **Язык LuCI:** английский

### Прошивка (eMMC)

Образ прошит с Ubuntu-ПК: RAM-boot через `fastboot`, затем `update-bootloader.sh -e`, затем запись `emmc.img`. Инструменты загрузчика см. в апстримном PR. Последующие обновления можно делать через sysupgrade.

### Благодарности

- [OpenWrt](https://openwrt.org) и PR [#23231](https://github.com/openwrt/openwrt/pull/23231) автора dhewg
- [Nikki](https://github.com/nikkinikki-org/OpenWrt-nikki) / [mihomo](https://github.com/MetaCubeX/mihomo)
- [naizhao/immortalwrt-orangepi-r2s](https://github.com/naizhao/immortalwrt-orangepi-r2s) — прежний порт на вендорском дереве
