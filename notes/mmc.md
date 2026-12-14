# MSDC: SD card and eMMC

The MT7986 has one MSDC (MediaTek SD/MMC) host controller. On the
BPI-R3 it drives either the microSD slot or the onboard 8 GB eMMC, and
a DIP switch selects which: one controller, two storage devices, and a
small plastic switch to keep the peace. The FreeBSD driver runs SD
cards and the eMMC in default and high-speed mode, up to 52 MHz, with
interrupts and descriptor DMA, under mmc(4) or MMCCAM.

An earlier version also ran the eMMC in HS200 and HS400 and read at
about 170 MB/s, the same as Linux. For review that was cut back to the
part every MSDC version shares; the tuning code comes back as a
follow-up. Its findings are kept below, under
[HS200 and HS400](#hs200-and-hs400-earlier-version).

## Status

In FreeBSD main since 14 December 2026:

| Commit | Review | Subject |
|---|---|---|
| [dcb39c2e7014](https://cgit.freebsd.org/src/commit/?id=dcb39c2e7014) | [D61959](https://reviews.freebsd.org/D61959) | dtb/mediatek: Build the BPI-R3 eMMC and SD overlays |
| [29168dee2841](https://cgit.freebsd.org/src/commit/?id=29168dee2841) | [D61960](https://reviews.freebsd.org/D61960) | mmc: Add MediaTek MSDC SD/MMC controller driver |

- Review asked for MMCCAM support (added), for a per-version
  description instead of MT7986 constants in the common code, and for a
  few FreeBSD idioms.
- Tested on SD and eMMC with FreeBSD main plus these two commits only,
  with no pinctrl driver (firmware's pin setup).
- Not supported yet: DDR52, HS200 and HS400, SD UHS-I and 1.8 V
  signaling, SDIO, suspend/resume.

## Hardware

### One controller, two devices

The SoC has a single MSDC, `mmc0` at 0x11230000. On the BPI-R3, three
SGM7222 analog switches route its CLK, CMD and DAT0-3 to either the
microSD slot or the eMMC; DAT4-7 and the eMMC reset go straight to the
eMMC. Switch D of DIP switch SW1 drives the select line (on: SD, off:
eMMC). No GPIO controls it: the resistor that would connect GPIO_0 is
not fitted. Changing devices takes a fingernail, not a driver.

We tested with SW1 (A B C D) at 1111 (boot from SD, bus on SD), 1011
(boot from SPI NAND, bus on SD) and 1010 (boot from SPI NAND, bus on
eMMC); see [booting.md](booting.md). In U-Boot booted from eMMC,
flipping switch D at the prompt and running `mmc rescan` worked in both
directions, with each device reading correctly afterwards. From the
SD-booted U-Boot, flipping to eMMC made the board go silent (not
diagnosed). Under FreeBSD running from a RAM disk, flipping from SD to
eMMC works: `devctl detach mmc0`, flip, `devctl attach mmc0`, and the
eMMC attaches as on a normal boot. The eMMC installer relies on it (see
[booting.md](booting.md)).

### Device tree

`mt7986a-bananapi-bpi-r3.dts` leaves `mmc0` disabled and gives it a
fixed 3.3 V `vmmc-supply`, a fixed 1.8 V `vqmmc-supply`, and pin states
`default` and `state_uhs`. One of two upstream overlays enables it, and
the overlay must match switch D:

- `mt7986a-bananapi-bpi-r3-sd.dtso` sets 4-bit, 52 MHz,
  `cap-sd-highspeed`.
- `mt7986a-bananapi-bpi-r3-emmc.dtso` sets 8-bit, 200 MHz,
  `mmc-hs200-1_8v`, `mmc-hs400-1_8v`, `hs400-ds-delay = <0x14014>`,
  `non-removable`, `no-sd` and `no-sdio`.

With D61959 the DTB module builds both overlays next to the DTB, and
loader(8) applies one through `fdt_overlays`. For netboot we merged it
into the DTB with fdtoverlay. The driver caps the eMMC at 52 MHz
whatever the overlay asks for.

### Registers, interrupt, clocks

- Two register windows: the MSDC block at 0x11230000 and the pad timing
  block ("top") at 0x11c20000. The top block holds the command and data
  sample delays (`TOP_CMD` 0x04 bits 9:5, `TOP_CONTROL` 0x00 bits 11:7)
  and the HS400 data strobe delay (`PAD_DS_TUNE` 0x0c).
- Interrupt: GIC SPI 143, level high.
- Clocks, by DT name: `source` is `emmc_416m_sel` on MPLL (416 MHz),
  `hclk` comes from `emmc_250m_sel` (250 MHz), and `source_cg` is a
  gate. The optional `bus_clk` and `sys_cg` run at 156.25 and
  78.125 MHz from the system AXI clock. `assigned-clocks` sets the
  parents; see [clocks.md](clocks.md). An optional `hrst` reset is
  supported, but the MT7986 DT has none.
- MSDC versions differ in a set of feature flags that MediaTek's TF-A
  driver names. For the MT7986 the driver sets the same ones TF-A does:
  stopped-clock fix (`PATCH1` 0xb4 stop delay 3, FIFO valid select
  bits in `SDC_FIFO_CFG` cleared), busy check off, asynchronous FIFO
  (response wait 3 in `PATCH2` 0xb8 bits 3:2), RX enhance and data
  tune in the TOP block, and 64 GiB support (`PATCH2`), which also
  makes BD lengths 24 bits wide. It turns off the internal card detect
  (`MSDC_PS` bit 0). An earlier version wrote whole register values
  taken from Linux (`PATCH0` 0x403c0046, `PATCH1` 0xffff4309); both
  work on this board.

### Card clock

The card clock is the 416 MHz source through an integer divider n in
`MSDC_CFG` bits 19:8, with the mode in bits 21:20:

| Mode (bits 21:20) | Card clock |
|---|---|
| 0, SDR | source / (4n), or source / 2 for n = 0 |
| 1 | Bypasses the divider |
| 2, DDR52 | source / (8n), or source / 4 for n = 0 |
| 3, HS400 | source / (8n), or source / 4 for n = 0 |

A driver must never round above the request, so the card can end up
well below the requested clock:

| Timing | Requested | Actual |
|---|---|---|
| SD high speed | 50 MHz | 34.67 MHz |
| eMMC high speed | 52 MHz | 52 MHz |
| eMMC HS200, HS400 (DDR) | 200 MHz | 104 MHz |

Linux on this board also runs HS400 at 104 MHz for a 200 MHz request.
The current driver stops at the first two rows.

### Descriptor DMA

Each request uses one GPD (general packet descriptor, 28 bytes) that
points to a chain of BDs (buffer descriptors, 16 bytes), one per
physical segment; a second, empty GPD ends the chain.

| Descriptor | Word | Contents |
|---|---|---|
| GPD | 0 | HWO (bit 0), BDP (bit 1), checksum (bits 15:8) |
| GPD | 1 | Next GPD |
| GPD | 2 | First BD |
| BD | 0 | EOL (bit 0), checksum (bits 15:8), address bits 35:32 (in bits 31:28) |
| BD | 1 | Next BD |
| BD | 2 | Address bits 31:0 |
| BD | 3 | Length |

The checksum in word 0 bits 15:8 is 0xff minus the byte sum of the
descriptor's first 16 bytes. With `DMA_CFG` (0x9c) bit 1 set and bit 16
clear, the controller checks it and raises interrupt bit 17 (BD) or 18
(GPD) on a bad sum.

The engine is driven through these registers:

- `DMA_SA` (0x90) takes the chain address, with `DMA_HIGH` (0x8c) 0.
- `DMA_CTRL` (0x98) gets descriptor mode (bit 8), 64-byte bursts
  (6 << 12) and start (bit 0).
- `PATCH2` bit 1 enables 36-bit data addresses (address bits 35:32 in
  BD word 0). The driver keeps data below 4 GiB instead; the BPI-R3 has
  2 GiB.
- `DMA_CFG` bit 0 shows the engine active.

## FreeBSD driver

Code: `sys/dev/mmc/host/mtk_msdc.c` and `mtk_msdc.h` (about 1,390
lines), `device mtk_msdc` in `sys/arm64/conf/std.mediatek`, and an
entry in `sys/conf/files.arm64`. The driver attaches to
`mediatek,mt7986-mmc` on simplebus and implements the mmcbr methods
(request, update_ios, get_ro, acquire_host, release_host) for the stock
mmc(4) and mmcsd(4), and the mmc_sim methods for MMCCAM. The eMMC shows
up as `mmcsd0` plus `mmcsd0boot0`, `mmcsd0boot1` and `mmcsd0rpmb`, or
as `sdda0` under MMCCAM.

How it got here: a polled PIO prototype came first and had write
timeouts and filesystem panics on a slow card. It was educational,
mostly about fsck. The rewrite used interrupts and DMA through a
128 KiB bounce buffer, then descriptor DMA, which raised SD reads from
14.5 to 16.5 MB/s. HS200, HS400 and retuning came next, and then
review preparation took most of them out again: the reviewed driver is
about 600 lines shorter than the one that ran HS400.

### One driver, several MSDC versions

MSDC has gone through several versions across MediaTek's SoCs. They
share the register set and the descriptor format and differ in a few
details, so the driver keeps those in a per-version description,
selected by the compatible string:

- the width of the clock divider field (12 bits on the MT7986),
- the longest buffer one BD can take (24-bit lengths here),
- an init function that sets the version's feature flags.

Only the MT7986 is described so far. Its clocks follow the binding's
list, so the other versions' clock sets need no code.

### Requests and interrupts

A request runs as a small state machine (start, command, data, DMA
idle, busy), driven by the interrupt handler and one callout; done
callbacks run outside the driver mutex. Under MMCCAM a CCB is wrapped in
the same request structure and runs through the same path.

Buffers are mapped directly with busdma (`BUS_DMA_NOWAIT`): up to
512 KiB and 129 segments, below 4 GiB, so mmcsd sees a 1024-block
limit. A mapping failure fails the request with `MMC_ERR_NO_MEMORY`
before any command goes out.

The command is sent first and DMA starts after its response, as in the
manual's flow. A transfer is done once transfer complete (interrupt
bit 12) and DMA done (bit 13) have both arrived, in either order, and
`DMA_CFG` shows the engine idle. Multi-block transfers end with the
CMD12 that mmcsd supplies. The controller does not wait for a busy
card, so R1b commands and writes then poll DAT0 (`MSDC_PS` bit 16)
every 1 ms.

Error bits: command timeout 9, response CRC 10, data timeout 14, data
CRC 15, DMA protection 19, AXI error 23.

### Timeouts

| Phase | Software deadline |
|---|---|
| Commands and reads | 10 s |
| Write data and the busy wait after it | 30 s |

The long write deadline is there for slow cards; see the APPSD card
under [Pitfalls](#pitfalls). The hardware data timeout (`SDC_CFG` bits
31:24, units of 2^20 card clocks) is about 2 s.

A stop error is copied to the main command, because `mmcsd_rw()` checks
only the main command. Otherwise a failed stop would look like
successful I/O.

### Error recovery

The driver masks interrupts, stops DMA, syncs and unloads the map, then
resets the controller (`MSDC_CFG` bit 2) and FIFO (`MSDC_FIFOCS` bit
31). If `DMA_STOP` does not idle the engine, a controller reset
follows; on the board that always stopped it. Only if the engine is
still active after that does the driver panic, since it could still
write to memory that is being handed back.

### Voltages and modes

Only fixed supplies are used: `vmmc` 3.3 V and `vqmmc` as the DT
gives it. Nothing is switched, and only 3.3 V signaling is offered.
Supported timings: default and high speed, SD and eMMC, up to 52 MHz,
4-bit or 8-bit.

## HS200 and HS400 (earlier version)

These ran on the board with the earlier driver, `mt7986_msdc`, and are
the plan for the follow-up. The DT overlay for the eMMC already carries
what they need.

### HS200 tuning

The command and data sample delays move together over 32 cells. At
each cell the driver issued CMD21 itself; a cell passed if the read had
no error and matched the JEDEC tuning block. The falling edge
(`MSDC_IOCON` bits 1, 2, 8) was swept only if the rising-edge window
was under 16 cells. The middle of the longest window had to pass 8
more reads. Tuned values applied only above 52 MHz. On our eMMC all 32
cells passed on the rising edge at 104 MHz, and cell 16 was used.

### HS400 strobe tuning

In HS400 the data strobe clocks read data in. Before the HS200 sweep
the driver loaded the DT `hs400-ds-delay` into `PAD_DS_TUNE` (TOP block
0x0c) and set `EMMC50_CFG3` (0x220) OUTS_WR to 2, as MediaTek does;
afterwards only the command delay was kept.

FreeBSD's MMC layer has no hook after its switch to HS400, so the
strobe was tuned the first time update_ios ran in HS400 above 52 MHz.
The driver swept DLY1 (`PAD_DS_TUNE` bits 14:10, select bit 16) over
0-31 with EXT_CSD reads. A delay passed if its read had no error and
returned the contents most reads agreed on (compared by hash). If fewer
than two reads agreed, the DT value stayed. Taking the first good read
as the reference was rejected: a misread with a valid CRC could become
the reference.

On our board 23 cells (9 to 31) passed, cell 20 was used, and
`PAD_DS_TUNE` ended at 0x15014, the same value Linux's tuning reaches
on this board.

### Retuning

A command or data CRC error above 52 MHz after a successful tuning set
a retune request. The `RETUNE_REQ` ivar then always returned
`retune_req_reset`, because mmc.c ignores a non-reset retune in HS400.
The MMC layer switched HS400 to HS200, called tune, switched back, and
the strobe sweep ran again. There was no periodic retuning. A sysctl
could force a retune; the reviewed driver has no sysctls.

## Testing

A storage driver is judged by what it does to your data, so every
version started out cautious.

### The reviewed driver

FreeBSD main plus D61959 and D61960 only (no pinctrl or network
driver), `GENERIC` with INVARIANTS and WITNESS, root on the eMMC:

- eMMC at 52 MHz, 8-bit: a 512 MiB raw read at 48 MB/s; both boot
  partitions read correctly (CMD6 partition switch); a 64 MiB write and
  500 4 KiB writes, each with fsync (cache flush), intact after a
  reboot; a 4 MiB TRIM reads back as zeros. No mmcsd errors, no WITNESS
  or INVARIANTS reports.
- The same under `GENERIC-MMCCAM` (`sdda0`, root on the eMMC), except
  TRIM, which sdda does not support.
- SD (32 GB SDHC, high speed, 4-bit, root in RAM): files read back the
  same as under another kernel, a 32 MiB write with fsync survived a
  remount, 200 small writes with fsync, fsck clean. Pulling the card
  during a read failed that request with a CRC error and later ones
  with a command timeout, all as `EIO`; no hang, no panic.
- Builds: arm64 `GENERIC` and `GENERIC-MMCCAM` with modules, their
  NODEBUG variants, `MEDIATEK`, `LINT`, `LINT-FDT` and `LINT-ACPI`.

### The earlier driver

The earlier driver was tested harder, in every mode it supported:

- New versions first booted with a read-only root and compared file and
  raw partition hashes with known values before any write. eMMC tests
  ran from a netbooted kernel with a memory-disk root, so nothing on
  the device was mounted, after a backup taken under Linux.
- Write workload: a 256 MiB file written with O_DIRECT, a distinct
  pattern in every 512-byte sector. Each of four rounds rewrites it,
  makes 512 random overwrites of 512 bytes to 512 KiB, and reads it all
  back. Persistence: reboot, mount read-only, verify, check that
  `dma_bytes` grew by the file size, then `fsck_ufs -fn`.
- Each version also ran against a userland model of the registers and
  card under ASan and UBSan (12,722 scenarios for its last version).

| Device and mode | Clock | Read | Workload |
|---|---|---|---|
| SanDisk 32 GB SDHC, high speed | 34.67 MHz, 4-bit | 16.5 MB/s | 237.8 s |
| eMMC high speed | 52 MHz, 8-bit | 40.7 MB/s | 94.2 s |
| eMMC HS200 | 104 MHz, 8-bit | 94 MB/s | 70.3 s |
| eMMC HS400 | 104 MHz DDR, 8-bit | 170.4 MB/s | 59.3 s |
| Linux 6.12, eMMC HS400 | 104 MHz DDR, 8-bit | 167.5 MB/s | not run |

The SD read figure is a 256 MiB file read from the card, close to the
17.3 MB/s a 4-bit bus at 34.67 MHz carries. The eMMC read figures are
1 GiB raw reads. The eMMC is a Kioxia 8 GB eMMC 5.1 (`008GB0`).

Other results, all with zero errors and zero software timeouts:

- **SD:** 11 warm reboots and a cold power cycle passed with the
  descriptor-DMA version, each cycle re-verifying all earlier files.
  The last version repeated the workload (237.8 s, before 237.5 s).
- **SD erase:** an aligned 4 MiB delete sent CMD32, CMD33, CMD38 and
  read back zeros. An unaligned delete sent nothing; mmcsd erases only
  whole erase sectors (4 MiB on this card).
- **eMMC:** the whole 7.8 GB user area and both boot partitions matched
  hashes taken under Linux. Workloads and persistence passed in every
  mode. 9 forced retunes (8 under read load) all chose the same delays.
  TRIM works on exact sectors (CMD35, CMD36, CMD38). 10 netboot cycles
  and a cold power cycle each tuned the same and verified every file.
- **First series plus that commit only** (no pinctrl driver, firmware
  pin setup): SD and eMMC HS400 both passed.

## Pitfalls

- **The eMMC bus test write wedges the card under descriptor DMA.**
  `mmc_test_bus_width()` sends CMD19 BUSTEST_W (8 bytes) to every MMC
  card. Through descriptor DMA the data never left the controller: DMA
  stayed active with no interrupt and no hardware data timeout for
  30 s, and `DMA_STOP` did not stop it (a controller reset did). A
  smaller burst did not help, and we do not know why. The card then
  answered no command until a power cycle; CMD0 and a warm reboot did
  not recover it. The driver now sends this data by PIO through
  `MSDC_TXDATA` (0x18). That ends in a hardware data timeout,
  consistent with the card sending no CRC status, and the card stays
  usable. FreeBSD ignores the BUSTEST_W result and CMD14 picks the
  width. Linux and U-Boot do not send CMD19 here; they compare EXT_CSD
  instead. MMCCAM does not send it either.
- **Some SD cards take over 10 s to finish a write.** On a 16 GB card
  that identifies as APPSD, 4 KiB writes took up to 17.4 s, most about
  1.5 or 3 s, and CMD12 after a write stayed busy for over 10 s. During
  a stall the controller sat in the data phase with DAT0 low, DMA idle
  and no transfer-complete interrupt; the 2 s hardware data timeout
  does not cover this. A lower clock (20.8 MHz) did not help. A SanDisk
  card ran the same workload about 20 times faster (slowest write
  0.79 s), so for once it really was the card and not the driver. With
  30 s deadlines, a rewrite of all 64 UFS backup superblocks on the
  APPSD card passed (187 s).
- **The DT gives the SD slot a 1.8 V VQMMC too.** SD cards still use
  3.3 V signaling. The public schematics show SD_VDD and the bus
  switches on 3.3 V but do not settle the SoC pad supply. The driver
  switches nothing and does not enable UHS; the upstream SD overlay
  lists no UHS modes either.
- **`no-sd` is not enforced.** A boot with the eMMC overlay and switch
  D still at SD attached the SD card at 4-bit high speed.
- **The DT strobe value is only a start.** The DT gives 0x14014 (DLY1
  16); our sweep and Linux both end at 0x15014 (DLY1 20).
- **Misleading messages.** The `mmcsd0` line prints the requested clock
  (50 or 52 MHz), not the divided one. The `mmc0` bus line lists the
  card's best timing ("HS400 with enhanced strobe" here), not the one
  in use. Each eMMC boot has 13 expected probe failures (four each of
  CMD8, CMD55 and CMD2, one CMD19), which bootverbose shows.
- **Testing traps.** Without `options DIRECTIO`, a same-boot verify was
  served from the page cache even with O_DIRECT; reboot or watch
  `dma_bytes`. Opening the whole disk for writing with
  `kern.geom.debugflags=16` while a partition was mounted panicked an
  INVARIANTS kernel in GEOM ("spoiling cp->ace = 1"), not in the
  driver. The reviewed driver has no `dma_bytes` counter; a reboot does
  the same job.

## Open items

- HS200 and HS400 on top of the reviewed driver, then DDR52.
- SD UHS-I (needs voltage switching and the board's pad wiring), SDIO
  interrupts, suspend/resume, runtime power management.
- The BPI-R3 DT has no card detect or write protect GPIO, so the card
  is assumed present. Pulling it fails requests cleanly, but there is no
  hot-plug.
- Untested: data above 4 GiB (the board has 2 GiB), detaching the
  driver itself (root is on the eMMC), power loss during writes, the
  APPSD card with descriptor DMA, and flipping D from the eMMC back to
  the SD card under FreeBSD (SD to eMMC works, see above).
- Erase and other data-less R1b commands get the 10 s deadline; the
  legacy request API passes no per-command busy timeout. Our erase and
  TRIM tests finished in under 1 s.

## References

- MT7986A Reference Manual for BPI-R3, v1.0, section 2.3, MMC and SD
  Controller. Distributed by Banana Pi:
  <https://wiki.banana-pi.org/Banana_Pi_BPI-R3>
- MediaTek TF-A `plat/mediatek/apsoc_common/drivers/mmc/mtk-sd.c`
  (BSD-3-Clause), for the per-version feature flags:
  <https://github.com/mtk-openwrt/arm-trusted-firmware/blob/a229810586d8/plat/mediatek/apsoc_common/drivers/mmc/mtk-sd.c>
- Linux v6.12 `drivers/mmc/host/mtk-sd.c`, hardware reference only:
  <https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/drivers/mmc/host/mtk-sd.c?h=v6.12>
- U-Boot v2025.10 `drivers/mmc/mtk-sd.c`, hardware reference only:
  <https://source.denx.de/u-boot/u-boot/-/blob/v2025.10/drivers/mmc/mtk-sd.c>
- `sys/contrib/device-tree/Bindings/mmc/mtk-sd.yaml`; `mt7986a.dtsi`
  and the BPI-R3 DTS and overlays in
  `sys/contrib/device-tree/src/arm64/mediatek/`.
- `sys/dev/mmc/mmc.c`, `mmcsd.c`, `mmc_subr.c`, `mmcbr_if.m`;
  `sys/cam/mmc/mmc_sim.c` and `sys/dev/rtsx/rtsx.c` for MMCCAM.
- Reviews: <https://reviews.freebsd.org/D61959>,
  <https://reviews.freebsd.org/D61960>
- JEDEC eMMC standard (JESD84-B51): CMD21 tuning block pattern.
- BPI-R3 schematic, linked from
  <https://docs.banana-pi.org/en/BPI-R3/BananaPi_BPI-R3>; SD/eMMC mux
  excerpt:
  <https://forum.banana-pi.org/t/bpi-r3-what-is-sd-emmc-sel-connected-to/14976>
- DIP switch settings:
  <https://forum.banana-pi.org/t/banana-pi-r3-how-to-flash-nor-nand-or-emmc-from-the-sd-cards-bootmenu/19719>
