# Centipede for KriSTer (AMD Kria KV260)

KV260 port of **Centipede** (`centipede`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Arcade
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 256x240 @ 60.00 Hz, AXI_ERR=0
- **Test Media:** Centipede arcade ROM set (MRA-packed) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1403.125 MHz` (err `0.0024%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/Arcade-Centipede_MiSTer](https://github.com/MiSTer-devel/Arcade-Centipede_MiSTer)
- **Upstream Commit:** `709666e7e94b`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_centipede_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`centipede.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/Arcade-Centipede_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `709666e7e94b`:
   ```bash
   git clone https://github.com/MiSTer-devel/Arcade-Centipede_MiSTer.git Arcade-Centipede_KriSTer/upstream
   git -C Arcade-Centipede_KriSTer/upstream checkout 709666e7e94b
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/Arcade-Centipede_KriSTer/upstream"
   vivado -mode batch -source Arcade-Centipede_KriSTer/kv260/build_centipede_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/centipede.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/Arcade-Centipede_MiSTer`.
