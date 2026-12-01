# Airoha AN7581/AN7583 PON gateway support

This branch adds support for Airoha AN7581/AN7583 based PON gateways
(ONT/ONU devices) on top of OpenWrt main.

## Supported devices

| Vendor | Model | Storage | PON frontend | Notes |
| --- | --- | --- | --- | --- |
| ZNXT | ZN504XG-D | SPI NAND | EN7572 | 2.5G + 3x GbE |
| ZNXT | ZN515XG-D | SPI NAND | EN7572 | 2.5G + 3x GbE, MT7916 |
| FiberHome | HG5382A | parallel NAND | paged BOSA | 4x GbE, GPY211C 2.5G |
| FiberHome | HG5585F CT / CU | parallel NAND | paged BOSA | 4x GbE, MT7916, usb-sfp variants |
| FiberHome | AN4475-G2 | SPI NAND | paged BOSA | 2.5G combo + 4x GbE + FTTR |
| Gemtek | XG2010G | SPI NAND | EN7572 | 2x 10G + 2.5G + GbE |
| UnionMan | UNG00A | SPI NAND | EN7572 | 2.5G + 3x GbE |
| H3C | HM2004-DU | SPI NAND | EN7572 | 2.5G + 3x GbE + FTTR |
| Nokia | XG-040G-MD / TF | SPI NAND | paged BOSA | UBI layout, bosa/ri volumes |

## Architecture

The PON support is split in two layers:

1. **Kernel** — the PCS driver gains PON line modes (GPON, XG-PON,
   XGS-PON, 10G/1G and 10G/10G EPON) and the Ethernet driver exposes a
   GDM2 PON netdev with GEM/T-CONT/LLID classification.  OMCI and OAM
   traffic is carried over dedicated control netdevs while the Ethernet
   driver keeps ownership of QDMA, DMA, IRQ and NAPI.

   The PON controller interface is exported via `include/linux/airoha-eth.h`
   (`airoha_pon_link_ops` and `airoha_eth_pon_*`), so the protocol driver
   binds to the data path without touching Ethernet internals.

2. **User space** — the xPON MAC driver, optical frontend drivers and the
   OMCI/OAM agent are provided as packages from external feeds:

   ```
   src-git pon_drivers   https://github.com/pbs05/openwrt-pon-drivers.git^<commit>
   src-git pon_userspace https://github.com/pbs05/openwrt-pon-userspace.git^<commit>
   ```

   `airoha-pond` (Rust) implements the OMCI/OAM agent, `airoha-ponctl`
   configures the line, and `luci-app-pon` provides the web UI.

## Patch provenance

Most of the PON kernel work originates from
[PonWrt](https://github.com/pbs05/ponwrt) by pbs05, which in turn builds
on the net-next v15 Airoha PCS series.  The original authorship is kept
in each patch header.

Six patches are taken from PonWrt rather than from upstream because the
board support depends on the newer revision:

| Patch | Reason |
| --- | --- |
| `220-05-dt-bindings-phy-Add-documentation-for-Airoha-AN7581-` | additionally provides `include/dt-bindings/phy/airoha,an7581-usb-phy.h` |
| `310-09-net-pcs-airoha-add-PCS-driver-for-Airoha-AN7581-SoC` | net-next v15 revision |
| `310-10-net-airoha-add-phylink-support` | net-next v15 revision |
| `605-net-pcs-airoha-add-support-for-optional-xfi-reset-li` | adapted to v15 |
| `606-net-pcs-airoha-fix-an7583-port-count` | adapted to v15 |
| `915-01-net-netfilter-flowtable-Add-the-capability-to-offloa` | adapted to the bridge flowtable series |

`608-net-pcs-airoha-add-AN7581-PON-line-modes` must be applied: it
carries the PON line mode implementation (including
`include/linux/pcs/pcs-airoha.h`) which is not part of the v15 PCS
driver revision alone.

## Building

```sh
./scripts/feeds update -a
./scripts/feeds install -a

cp configs/an7581-zn504xg-d.config .config   # or select in menuconfig
make defconfig
make -j$(nproc)
```

Images are written to `bin/targets/airoha/an7581/`.

The `factory` volume must be populated with the board's calibration and
identity data (serial number, MAC addresses) before the device can
register on a PON network.  Back up the stock partitions first; the
vendor layout differs per board family.

## Upstream status

The following pieces are candidates for upstream submission, roughly in
order of independence:

1. `generic: add UBINIZE_PARTS_AFTER` — generic image code, no Airoha
   dependency.
2. `kernel: add kmod-nf-conntrack-bridge` — generic package.
3. `firewall4` / `netifd` bridge flowtable support — generic, but
   depends on the bridge flowtable kernel series.
4. `airoha: refresh PCS driver to net-next v15` — tracks the posted
   net-next series.
5. `airoha: PON line modes` / `PON data and control paths` — depend on
   the net-next PCS series being merged.
6. Board devicetree and image definitions — self-contained once the
   kernel pieces are in place.

The bridge flowtable series (`675-*`) is a larger backport and is
probably better submitted separately.

## Notes

- The xPON MAC, optical frontend and OMCI agent are **not** in this
  repository; they are external feeds.  Pin them to explicit commits
  rather than tracking a branch head.
- `xpon_mac` nodes in the SoC devicetree are historical and unused by
  the current PON data path; the PON netdev is selected by the
  `airoha,pon-data-path` property on `&gdm2`.
- PON registration (OMCI) needs valid calibration and identity data.
  Without it the line driver loads but the ONU never reaches O5.
