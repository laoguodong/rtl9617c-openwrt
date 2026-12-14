# PT1500 WireGuard / natmap 固件构建记录（2026-12-14）

## 产物

目录 `output/pt1500-wgnatmap-20261214/`：

| 文件 | 大小 | SHA-256 |
|---|---|---|
| `openwrt-wgnatmap-...-squashfs-sysupgrade.itb` | 52,953,426 | `b8df80dc3f1073242412edda6c50643c06641b143db1b32f7f25ca0956595f26` |
| `openwrt-wgnatmap-...-initramfs-recovery.itb` | 63,963,136 | `4b93de96eeace1b9f8b08becb2b65df0d694cd92bddc897cde691d173b50392a` |

版本 `r0+207-c25400bd6`，Linux 6.18.64，rtl9617c/generic，profile `youhua_pt1500_h01_2p5g`。
`CONFIG_EXTRA_IMAGE_NAME="wgnatmap"`。内核模块 vermagic 全部 `6.18.64 SMP mod_unload aarch64`。

**默认 LAN 恢复为 192.168.1.1**：上一轮 CMCC 构建的 `.config` 是 `.98` + preinit + `99-lan-ip` 那套，
这次构建前把它退回 `# CONFIG_PREINITOPT is not set` / `PREINIT_IP="192.168.1.1"` /
`# CONFIG_TARGET_DEFAULT_LAN_IP_FROM_PREINIT is not set`，镜像内 `lib/preinit/00_preinit.conf`
的 `pi_ip` 与 `etc/board.d/99-lan-ip` 存在与否都已实际核对。

## 包增量（相对上一版 manifest）

新增 25 个条目，删除 0 个：

```
iputils-arping jq ss tmux qrencode libqrencode
natmap luci-app-natmap luci-i18n-natmap-zh-cn stuntman-client
kmod-wireguard wireguard-tools luci-proto-wireguard rpcd-mod-wireguard
kmod-crypto-hash kmod-crypto-kpp kmod-crypto-lib-chacha20 kmod-crypto-lib-chacha20poly1305
kmod-crypto-lib-curve25519 kmod-crypto-lib-poly1305 kmod-udptunnel4 kmod-udptunnel6
libevent2-core7 libstdcpp6
```

`kmod-tcp-bbr` 本来就在基线 manifest 里（`CONFIG_PACKAGE_kmod-tcp-bbr` 之前是 not set，
但基线里已有同名条目，来源是 target 公共包别的路径）。所有"必须保留"清单项逐条核对在 manifest 中，无缺失。

`kmod-rtl9617c-dpi` 保持默认开启（`CONFIG_PACKAGE_luci-app-rtl9617c-qos-v2_WITH_DPI=y`），
与上一版一致；镜像里 `etc/config/rtl9617c_qos_v2` 的 `config dpi / option enabled '1'` 也一致。

## 新增的自制包：stuntman-client

feeds 里没有 stuntman（muink 的 openwrt-stuntman 是外部 feed），本次写进 `package/stuntman/`：

- 源码取 jselbie/stunserver `1582042ca33f7`（v1.2.17），只打包 `stunclient`。
- 上游是手写 Makefile，`$(CXX)`/`$(AR)` 直接从环境拿 → 必须在 `MAKE_FLAGS` 显式传
  `CXX=$(TARGET_CXX)` 等，否则会用宿主 g++。
- 上游顶层 Makefile 的 `copybin` 会把二进制 cp 到根目录；它的 patsubst 规则又可能在 `make all`
  时直接吃掉 copybin，导致 `$(PKG_BUILD_DIR)/stunclient` 不存在。产物实际在 `client/stunclient`。
  → `install` 段必须指向 `$(PKG_BUILD_DIR)/client/stunclient`。
- 链接依赖实测只有 `libcrypto.so.3 / libstdc++.so.6 / libgcc_s / libc`，
  Boost 全是 header-only（shared_ptr/scoped_ptr/scoped_array/assert/crc）→ `PKG_BUILD_DEPENDS:=boost/host`
  只装头文件，不需要交叉编译 boost 库（也就没有拉进 boost 运行时包）。

## 构建坑

- `make world` 成功后，`package/base-files` 的 `ImageConfigOptions` 内容没变、
  但 staged rootfs 里的 `00_preinit.conf` 仍是旧值（`.98`）。只改 `.config` 里 PREINIT_*
  之后必须 `make package/base-files/clean` 再 `make world`，否则镜像里的 preinit 地址和
  `99-lan-ip` 全都是上一轮的。
- `-j32` 在这个 worker 里会被杀（见 FIELD-NOTES 第十三条），本次用 `-j12` + `nice -n 10`。

## 未做

未刷机、未在任何设备上启动该镜像。sysupgrade 保留配置刷写的实际表现、
WireGuard/natmap 实机握手与打洞均未验证。
