<!-- SPDX-License-Identifier: MIT -->
# Hardware reports

One row per reported configuration, from the table `geforce-bar1-resize check --report` prints (paste it into the
*Compatibility report* issue template). A maintainer marks a row `verified` only for a full boot on their own
hardware, or for a report with the journal, `lspci -vv` Region 1 and no Xid or AER lines; other complete reports are
`reported`. The script's label table (`LABELS` in `scripts/geforce-bar1-resize`) lists only `verified` and `reported`
rows of this table.

| card | id/subsys | vBIOS | VRAM | route | n | BAR1 | driver | kernel | topology | console | outcome | issue | date |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| RTX 3080 20GB (memory-modded), 2 cards | `10de:2206/10de:146d` | 94.02.27.00.14 | 20480 MiB | `0x610` | 9 | 32768 MiB | 615.71.09 | Linux 7.x | direct | yes (one card) | verified | none | 2026-10 |
| RTX 3080 20GB (memory-modded), 2 cards, NVIDIA vGPU-KVM host with 4 SR-IOV VFs per card | `10de:2206/10de:146d` | 94.02.27.00.14 | 20480 MiB | `0x610` | 9 | 32768 MiB | 580.159.01 | Linux 7.0 | direct | yes (one card) | verified | none | 2026-11 |
| RTX 3080 20GB (memory-modded), 2 cards, Proxmox VE 9.2 host (also through LXC), Threadripper 1920X / X399, with the predecessor 3080-20gb-rebar | `10de:2206/10de:146d` | 94.02.27.00.14 | 20480 MiB | `0x610` | 9 | 32768 MiB | 610.57.04, 615.71.09 (proprietary, then open) | Linux 6.14 | direct | yes (one card) | verified | [#1](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/1) | 2026-10 |
| RTX 3080 20GB (memory-modded), 9 cards behind two PLX `10b5:9797` switches, Supermicro SYS-4028GR-TRT2 (Xeon E5 v4), layout module | `10de:2206/10de:146d` | 94.02.27.00.14 | 20480 MiB | `0x610` | 9 | 32768 MiB | 615.71.09 | Linux 6.17 | switch | no | reported | [#3](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/3) | 2026-11 |
| RTX 3080 20GB (memory-modded), 1 card on a CPU root port of the same host | `10de:2206/10de:146d` | 94.02.27.00.14 | 20480 MiB | `0x610` | 9 | 32768 MiB | 615.71.09 | Linux 6.17 | direct | no | reported | [#3](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/3) | 2026-11 |
| RTX 3090 24GB (Gigabyte), behind a PLX `10b5:9797` switch of the same host, layout module | `10de:2204/1458:403b` | 94.02.26.08.1c | 24576 MiB | `0x610` | 9 | 32768 MiB | 615.71.09 | Linux 6.17 | switch | no | reported | [#3](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/3) | 2026-11 |
| GTX 1650 4GB (TU106, MSI), Gigabyte H310M S2H 2.0, the console card | `10de:1f0a/1462:8121` | 90.06.6f.00.13 | 4096 MiB | `0x610` | 6 | 4096 MiB | 620.70.06 | Linux 7.3 | direct | yes | verified | [#5](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/5) | 2026-11 |
| RTX 3080 12GB (Zotac), MSI B550 with Re-Size BAR Support off (the card boots at 256 MB), behind the chipset, the console card; a Tesla V100 beside it | `10de:220a/19da:b612` | 94.02.85.00.ba | 12288 MiB | resize | 8 | 16384 MiB | 580.178.04 (closed) | Linux 7.0 | switch (chipset) | yes | verified | none (the maintainers' test rig) | 2026-11 |
| The same card with `route=0x610` | `10de:220a/19da:b612` | 94.02.85.00.ba | 12288 MiB | `0x610` | 8 | 16384 MiB | 580.178.04 (closed) | Linux 7.0 | switch (chipset) | yes | verified | none (the maintainers' test rig) | 2026-11 |
| RTX 4080 SUPER 16GB (Zotac), MSI B650M with Re-Size BAR Support off (the card boots at 256 MB), on a CPU root port, the console card: the first Ada card | `10de:2702/19da:4702` | 95.03.44.00.dd | 16376 MiB | resize | 8 | 16384 MiB | 615.71.09 (open) | Linux 7.0 | direct | yes | verified | none (a maintainer's machine; `0x610` by hand below) | 2026-11 |
| Quadro RTX 4000 8GB (TU104GL, Dell), Dell PowerEdge R730 (Xeon E5-2699 v3), on a CPU root port, normally vfio-bound for passthrough: the first Quadro | `10de:1eb1/1028:12a0` | 90.04.62.00.05 | 8192 MiB | `0x610` | 7 | 8192 MiB | 615.71.09 (open) | Linux 7.0 (Proxmox VE) | direct | no | reported | [#7](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/7) | 2026-12 |

Every other card is untested: the service enlarges it when the structural checks pass, and logs it as `(untested)`.
A card with no route to its full VRAM size (no GA102-style `0x610` block, for example a Blackwell-like layout, and a
capability that lists less than VRAM) gets the largest size it lists, if that is above its current BAR1, and the log
says `below VRAM`; report it with the BAR1 it ended at.

A card whose BAR1 already equals its VRAM and that lists nothing larger (for example the 16 GB RTX 50 cards) has
nothing to enlarge and is never written. For NVIDIA's own static-BAR1 P2P on such a card with the 610 and 620
drivers, see [driver-option.md](driver-option.md#static-bar1-on-a-card-whose-bar1-equals-vram).

## The verified configuration in detail

| Measurement | Result |
|---|---|
| BAR1 | 256 → 32768 MiB |
| `0x610` / `0xbbc` | `00001001` → `00001c81` / `00001c00` → `000ffc00` |
| Pattern test through the aperture | default driver setting: about 10.2 GiB per card; `RMForceStaticBar1=0`: about 20.0 GiB (about 98 % of 20480 MiB); 0 mismatches |
| 512 MiB host-visible allocation | fails at 256 MiB BAR1, succeeds at 32 GiB |
| Xid / AER | 0 / 0 in all runs |
| Inference decode | about 78 tok/s at stock, about 80 tok/s at 32 GiB (no measurable difference) |
| CPU write through BAR1 | about 9.6 GB/s with a busy GPU (follows the PCIe link speed) |
| Persistence | applied at every boot; verified at warm reboots and cold power cycles, console card included |
| Host-visible allocation, `RMForceStaticBar1=0` (driver 615.71.09, static BAR1 off) | 19593 MiB and 19589 MiB on the two cards (about 19.6 GB) |
| SR-IOV vGPU host (NVIDIA vGPU-KVM driver 580.159.01, 4 VFs per card) | BAR1 Total 32768 MiB, BAR1 Used 1 MiB; the VFs and the vGPU types are unaffected; the resize runs after the SR-IOV preparation and before the driver; no Xid, AER or DMAR lines |
| Cards | each directly on a CPU root port (Linux 7.0 class kernel); the display card is included |

Test commands: `results/README.md`.

## Ada: `0x610` on an RTX 4080 SUPER (AD103)

The first Ada card: an RTX 4080 SUPER 16GB (Zotac, `10de:2702/19da:4702`, vBIOS 95.03.44.00.dd) on a CPU root port of
an MSI B650M board, the console card, open driver 615.71.09, Linux 7.0. Its vBIOS lists BAR1 up to 16 GB, so the
service takes the plain resize: verified at boot with Re-Size BAR Support off (256 → 16384 MiB, its row in the table above).

The `0x610` route was then run by hand on the same boot, not at boot: `geforce-bar1-resize boot --card <BDF>` with the
driver unloaded and the card's HDMI audio function unbound, BAR1 first set back to 256 MB
(`echo 8 > resource1_resize`), and a config entry `route=0x610 size=16G`, `32G` or `64G`.

| `size=` | VAL | `0x610` | `0xbbc` (sizes listed) | BAR1 | nvidia-smi BAR1 Total |
|---|---|---|---|---|---|
| stock | | `00001001` | `0007fc00` (to 16 GB) | 256 MiB | |
| `16G` | 8 | `00001c01` | `0007fc00` (to 16 GB) | 16384 MiB | 16384 MiB |
| `32G` | 9 | `00001c81` | `000ffc00` (to 32 GB) | 32768 MiB | 32768 MiB |
| `64G` | 10 | `00001d01` | `001ffc00` (to 64 GB) | 65536 MiB | 65536 MiB |

- The structural checks S1-S6 pass, with the stock values of GA102 (`0x60c` `00001801`, `0x610` `00001001`).
- The override widens the capability past what the vBIOS lists (32 and 64 GB): on AD103 the write from the host
  takes effect. The tool logged `armed and resized to ...` each time.
- Writing the stock `00001001` back (driver unbound, BAR1 at a size the vBIOS lists) returned `0xbbc` to `0007fc00`.
- In every state the driver started (no `RmInitAdapter failed`), 0 Xid, 0 AER.
- Pattern test through the BAR1-backed Vulkan memory type (`verify/vk_bar_verify.py --reserve-mib 0`), 0 mismatched
  words in each run: at 16 GiB, 15959 MiB mapped and checked (about 97 % of 16376 MiB), the same with
  `RMForceStaticBar1=0`; at 64 GiB with the driver's default setting, 8149 MiB (about half, as on the 3080 20GB at
  32 GiB).

## What only real hardware can show

Emulated hardware covers the script's decisions, the verification and restore paths and the layout module
([testing.md](testing.md)), but not:

- whether `0x610` latches and widens the capability on each family (Turing: confirmed on a TU106, [#5](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/5); Ada:
  confirmed on an AD103 by hand, [above](#ada-0x610-on-an-rtx-4080-super-ad103); GA103-GA107, AD102 and the other Ada
  chips, A-series still open);
- that BAR1 decode follows the new size, and that the driver initialises with a large BAR1 on that family, with and
  without `RMForceStaticBar1=0`;
- the console handover to `nvidia-drm` on a real GOP framebuffer, and int10h/CSM behaviour on unload;
- real PCIe switches (one report so far: two PLX switches, ten cards, [#3](https://github.com/noon-at-cgn/geforce-bar1-resize/issues/3)), firmware e820 reservations and
  64-bit MMIO limits, and a device reset followed by `repair`.

## Help wanted: RTX 4090 / 4090D 48GB (64 GiB BAR1)

The memory-modded 48GB 4090 and 4090D cap BAR1 at 32 GiB, less than their VRAM. Their vBIOS uses the same `0x610`
register as the 3080, and NVIDIA's own 48GB AD102 cards (L40S, RTX 6000 Ada) ship with 64 GiB. Whether AD102 accepts
the write from the host is untested. On an AD103 (RTX 4080 SUPER) it does: `VAL=10` gave exactly the values
below (`00001d01`, `001ffc00`), a 64 GiB BAR1, and the driver started on it
([Ada](#ada-0x610-on-an-rtx-4080-super-ad103)). If the driver has seen the card once (or `size=64G` is set for it),
`geforce-bar1-resize` plans `0x610 VAL=10` and a 64 GiB BAR1 for it; `sudo geforce-bar1-resize check --report` shows
the plan without writing anything.

To try it by hand instead, first make sure the card passes the structural checks:
`sudo geforce-bar1-resize check --vram 48G <BDF>` (`scripts/geforce-bar1-resize` in this repository if it is not
installed) must show `ok` for S1 to S6 and `PLAN    arm 0x610 VAL=10, resize to 65536 MiB`. Then, as root, with the
card idle and not driving the display (a power-off undoes it; nothing is flashed), arm and resize while the driver is
unbound. Bind the driver again only once BAR1 has its new size, or after disarming: never bind it to a card that is
armed but not resized.

```sh
BDF=0000:01:00.0                                  # your card, from lspci -Dnn -d 10de::0300
lspci -vv -s $BDF | grep 'Region 1'               # note the stock size: 256M is index 8, 32G is index 15
setpci -s $BDF 0x60c.L 0x610.L 0xbbc.L 0xdcc.L
echo $BDF > /sys/bus/pci/drivers/nvidia/unbind
setpci -s $BDF 0x610.L=00000d00:00000f80          # arm: size field 10 = 64 GiB
setpci -s $BDF 0x610.L 0xbbc.L                    # compare with the first read
```

Go on only if `0x610` reads as before except bits 11:7, now enable plus 10 (`0xd00`), and `0xbbc` lists every size it
listed before plus bit 20 (64 GiB): for example `00001001` and `000ffc00` before give `00001d01 001ffc00`. Otherwise
disarm, rebind and report the output:

```sh
setpci -s $BDF 0x610.L=00000000:00000f80          # disarm: bits 11:7 back to 0
echo $BDF > /sys/bus/pci/drivers/nvidia/bind
```

If both read as expected, resize, with the driver still unbound (also untested):

```sh
echo 16 > /sys/bus/pci/devices/$BDF/resource1_resize   # 16 = 64 GiB; "No space left" = address window too small
lspci -vv -s $BDF | grep 'Region 1'                     # expect [size=64G]
```

If Region 1 shows `[size=64G]`, bind the driver and check:

```sh
echo $BDF > /sys/bus/pci/drivers/nvidia/bind
nvidia-smi -q -d MEMORY | grep -A1 BAR1                  # expect Total 65536 MiB
```

Otherwise do not bind yet: if Region 1 no longer has its stock size, write the stock index back first
(`echo 8 > /sys/bus/pci/devices/$BDF/resource1_resize` for 256M), then disarm and bind as above.

The slot needs room for a 64 GiB-aligned BAR1 in the 64-bit address space (Above 4G Decoding on). Open an issue with
all the output, `lspci -nn`, the vBIOS version and the board, whether it worked or not.
