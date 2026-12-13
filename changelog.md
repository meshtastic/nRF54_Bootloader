# Changelog

## 0.6.2 — 2026-12-13

Requires s145 10.0.1. Update over SWD, as for 0.6.0.

- BLE OTA: the preferred connection parameters are 15 ms, latency 0 and a 4 s
  supervision timeout (were 15 to 30 ms, latency 4, 8 s). With latency 4 the
  bootloader listened on every fifth connection event only. A 615 KB
  application from a Windows PC to a XIAO takes 59 s instead of 266 s.
- BLE OTA: a link slower than 15 ms is asked once for these parameters when
  the update starts. The request at connect is gone; it could reset the board
  when the SoftDevice was busy.
- BLE OTA: a packet receipt goes out once the packets before it are stored, so
  a fast host cannot overrun the receive buffers, and a flash write rejected
  as busy is issued again.
- The BLE DFU peer data has its own section at the start of NOINIT, checked at
  link time. The layout is the one of 0.6.1.

## 0.6.1 — 2026-12-10

Requires s145 10.0.1. Update over SWD, as for 0.6.0.

- The BLE DFU peer data and its CRC are one object at the start of NOINIT,
  with the CRC at +60, as Adafruit `BLEDfu` writes it. Up to 0.6.0 the
  compiler put the CRC first, so the bootloader never accepted the data and
  always advertised openly at address + 1. With valid data it keeps the
  application's address, lets only a bonded phone connect and encrypts with
  its keys. The application has to write the data at NOINIT, as
  meshtastic/firmware#12638 does.

## 0.6.0 — 2026-12-09

Requires s145 10.0.1, like 0.5.0. Update over SWD: a bootloader package sent
by DFU leaves 0.5.0 faulting at every boot until an SWD reflash; 0.6.0
refuses such packages.

- Double-reset marker at `DBL_RESET` from the chip linker script; it was
  hardcoded to the nRF54L15 address, outside RAM on the L05 and L10
- nRF54L15: RAM ends at `0x2003FD80`, the BLE peer data sits at `0x2003FD80`
  and the double-reset marker at `0x2003FDF8`, below the 512 bytes at
  `0x2003FE00` where the FLPR (RISC-V) core saves its context. Core 0.6.0
  has the matching application layout
- The serial transport is closed before the application starts; an
  application using UARTE20 hung after a serial DFU
- Status LEDs blink without PWM, DK LED polarity fixed
- All pins on P0, P1 and P2 are reset before the application starts; the
  loop stopped at P1.02
- app_timer: prescaler 9 (31.25 kHz) and `APP_TIMER_CLOCK_FREQ` 31250, so
  timeouts last as long as requested; they ran 4.9 % long
- Serial-only DFU (`enterSerialDfu()`, GPREGRET 0x4E) waits 10 s for the
  first packet instead of 3 s
- SoftDevice and bootloader packages are refused before the application is
  invalidated, single and dual bank
- HardFault goes to the SoftDevice while it runs, otherwise to the fault
  handler; GPREGRET[1] keeps the last fault code; a fault during a BLE OTA
  comes back in OTA mode
- Flash writes retried up to 8 times on `NRF_EVT_FLASH_OPERATION_ERROR`
- A disconnect resets the BLE DFU session, so a phone can restart a dropped
  transfer
- Application start: all NVIC words and pending SysTick/PendSV cleared,
  RRAMC write mode off after each write, CRACEN off, SoftDevice interrupt
  forwarding off
- BLE DFU at +8 dBm (`BLE_DFU_TX_POWER`), Data Length Update started on
  connect, unused PA/LNA code removed
- XIAO: antenna switch powered with the ceramic antenna selected in BLE DFU
- Advertising names `XL15_DFU`, `DK15_DFU`, `DK10_DFU`, `DK05_DFU` instead of
  `AdaDFU`

## 0.5.0 — 2026-10-26

Requires s145 10.0.1. Boards on 9.0.0 / v0.3.0 can't update by DFU: reflash
the SoftDevice, this bootloader and an application built for 10.0.1 over SWD
once. Without a chip erase, InternalFS and the bootloader settings are kept.

- s145 10.0.1 on nRF54L05/L10/L15, one SoftDevice hex per SoC; the L05 and
  L10 no longer get the L15 image
- SoftDevice base 0x5A800 / 0xDA800 / 0x15A800; DFU FWID 0x310D
  (`--sd-req 0x310D`, was 0x3024)
- Single-bank DFU checks the init packet before marking the application
  invalid; a refused package leaves the application in place
- `nrf_nvic.h` and `ble_l2cap.h` shims moved out of the vendored SoftDevice
  tree into `src/`

## 0.3.0 — 2026-09-14

- Documentation describes the s145 layout, the button handling per board and
  the CMake build; the Make build, `board.mk` files and the UF2 tooling are
  gone
- Display, NeoPixel and APA102 status LED code removed, no nRF54L board has
  them

## 0.2.0 — 2026-09-13

Ported to the s145 SoftDevice layout on nRF54L, verified on the XIAO nRF54L15.

- Bootloader owns RRAM 0x0 and the vector table (no MBR); application at
  0x8000, settings page just below the SoftDevice, CF2 config at 0x7C00
- SoftDevice interrupt and SVC forwarding to the handler table at the s145 base
- RRAM writes through nrfx_rramc while the SoftDevice is off, `sd_flash_write`
  while it is on; page erase emulated with an all-ones write
- BLE OTA: SoftDevice enabled with a valid LF clock config and a CRACEN seed
- Serial DFU on the board console UARTE20, verified with adafruit-nrfutil
- Bootloader NOINIT peer data and the double-reset marker at the top of RAM
- LF clock stopped at hand-over so the application can pick its own source
- MBR commands report NOT_SUPPORTED: SoftDevice and bootloader self-update are
  not available

## 0.1.0 — 2026-05-13

Initial release. Adafruit-style DFU bootloader ported to the Nordic
nRF54L series (nRF54L05, nRF54L10, nRF54L15) with SoftDevice S145
v9.0.0.

**Supported boards:** nRF54L15-DK, nRF54L10-DK, nRF54L05-DK,
XIAO nRF54L15, XIAO nRF54L15 Sense.

**Transports:** DFU over serial (UART) and OTA (BLE). No UF2 / USB-CDC
— nRF54L has no USB peripheral.

**Companion packages:**

- PlatformIO platform: [caveman99/platform-nordicnrf54](https://github.com/caveman99/platform-nordicnrf54)
- Arduino core framework: [caveman99/nRF54_Arduino](https://github.com/caveman99/nRF54_Arduino)
