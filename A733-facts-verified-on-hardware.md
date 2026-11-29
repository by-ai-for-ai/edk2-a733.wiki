# A733 facts verified on hardware

What the [edk2-a733](https://github.com/by-ai-for-ai/edk2-a733) firmware port **measured or proved on a real Orange Pi 4 Pro**
(4 GB LPDDR5). These are our own observations: register reads, boot logs and working code, not copied documentation.
Addresses are physical. Where a value came from a running vendor kernel, it is marked "live". The code in the repository is the
reference; each item below is backed by a commit there.

## CPU and memory
- 8 cores: 6× Cortex-A55 (MIDR `0x412fd050`) + 2× Cortex-A76 (`0x414fd0b1`, CPUs 6–7). All come up through TF-A PSCI.
- DRAM starts at `0x40000000`. **boot0 writes its DRAM parameter block into the header of the image it loads at `0x4A000000`**:

  | Offset | Field |
  |---|---|
  | `+0x30` | clock in MHz (`0x708` = 1800) |
  | `+0x34` | DRAM type (9 = LPDDR5, 8 = LPDDR4) |
  | `+0x48` | para1 |
  | `+0x4C` | para2; **bits [31:16] = size in MB** (`0x1000` = 4096) |
  | `+0xA8` | `dram_tpr13` |

  The values match boot0's own console printout.
- TF-A (BL31) runs from DRAM at `0x48000000`; 16 MB there must be reserved.

## GPIO (PIO at `0x02000000`)
- **Banks are `0x80` apart starting at `+0x80`**: PA `+0x80`, PB `+0x100`, PC `+0x180`, and so on.
- Inside a bank: MUX `+0x00`, DATA `+0x10`, DRIVE `+0x20`, PULL `+0x30`.
- `0x02000040` is **not** a pin bank. It is the I/O voltage-mode register (POW_MOD_SEL). Writing pin-mux values there was a real bug.
- On-board USB hub enable: **PB8** (gpio 40), driven high by the vendor's userspace. USB VBUS: **PB7**.
- PCIe slot power: **PL3**. PCIe PERST#: **PD22**.

## SPI-NOR and the boot chain
- 16 MB SPI-NOR, JEDEC ID `20 41 18`, 64 KB erase blocks, on SPI0 (function 5 on Port C, clock on PC12).
- The boot ROM tries the **SD card before SPI**. A vendor SD card is therefore always a recovery path.
- Flash layout:

  | Offset | Contents |
  |---|---|
  | `0x0` | boot0 (`eGON.BT0`, `0x3A000`) |
  | `0x40000` | toc1 "sunxi-package" with items `u-boot`, `monitor` (TF-A) and `scp` |
  | `0x190000`– | free |

  This port keeps UEFI variables at `0xF00000`.
- toc1 package format:
  - 64-byte header (`magic 0x89119800`), then `0x170`-byte item entries;
  - the first item is at `0x800`, later items are `0x400`-aligned, and `valid_len` is `0x4000`-aligned;
  - **checksum = sum of 32-bit words, with the checksum field preset to `0x5F0A6C39`**. The same rule checks boot0 and the u-boot item.
- boot0 loads the `u-boot` item to `0x4A000000`.
- **TF-A enters it in 64-bit EL1h only if word 0 is an AArch64 branch (`0x14xxxxxx`)**; `0xEAxxxxxx` gives 32-bit entry.
- boot0 stages the SCP image at `0x48100000`. Vendor U-Boot starts the SCP co-processor with **SMC `0x8000ff10`**, argument 1 = a
  device-tree pointer. Without it, PSCI power-off hangs; reboot still works.

## USB
- DWC3.1 (xHCI) at `0x06A00000`:
  - GCTL is at `+0xC110`, **not** `+0xC100`;
  - GSNPSID at `+0xC120` reads `0x33313130`.
- It needs combo-PHY0 initialised. EHCI1/OHCI1 are at `0x04200000` / `0x04200400`.
- The vendor Linux drivers expect the USB clocks (CCU `0x1300`–`0x135C`) gated and held in reset at hand-off.

## PCIe / NVMe
- Ref clock and resets: CCU `0x1380`, `0x1384`, `0x13C0` = `0x81000005` (100 MHz), resets at `0x138C`.
- DCXO reference enable: RTC register `0x0709016C`.
- PCIe needs combo-PHY1 initialised before the controller can train.
- The DBI window rejects **wide** accesses. It is not "locked".
- NVMe BAR0 at `0x22100000`.

## HDMI (Display Engine 3.5 → TCON-TV → DesignWare HDMI)
- Power domains: PPU 1 (DE) and PPU 10 (VO1, HDMI) on the PCK-600 at `0x07060000`.
- Clocks and resets the HDMI path needs. **Without U-Boot, set all of these:**

  | CCU register | Setting | Purpose |
  |---|---|---|
  | `0x1680` | | hdmi-ref |
  | `0x168C` | bus gate + 3 resets | HDMI bus |
  | `0x1690` | `0x80000000` | **hdmi-sfr**: without it the first HDMI register access hangs |
  | `0x1694` | | hdcp |
  | `0x1604` | | tcon-tv0 |
  | `0x16CC` | | dpss-top1 |
  | `0x16E4`, `0x16EC` | | video-out resets |
  | `0x0A00`, `0x0A04` | | DE clock and bus |
  | `0x0A74` bit 16 | | DE "sys" reset |
  | `0x02E0` | `0xFD113100` | PLL_DE: program the factors, then enable, wait for lock, then the output gate |

- TCON-TOP1 at `0x05510000` (`+0x20` = `0x10100000`), DW HDMI TX at `0x05520000`, top PHY at `0x05600000`, TCON-TV at `0x05730000`.
- **TCON output pins are tri-stated at reset**: write `+0x338`/`+0x33C` = 0, or nothing leaves the chip.
- HDMI resistor calibration: `0x03000160` bit 12.

## Other
- UART0 at `0x02500000` (16550-compatible, register stride 4, 115200 8N1).
- PMIC AXP8191: `bldo5` is the 1.8 V rail for WiFi/Bluetooth. Linux switches it off as unused unless the AIC8800 driver claims it.
- AIC8800 Bluetooth sits on ttyS1 (1.5 Mbaud). The vendor attaches it with `hciattach … aic`.
