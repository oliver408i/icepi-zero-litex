## LiteX on IcePi Zero Guide
This guide walks through running a LiteX SoC with a VexRiscv CPU on the [IcePi Zero](https://github.com/cheyao/icepi-zero). This is not a fork or port of LiteX; it is an example guide and application. The IcePi Zero board is already supported by `litex_boards`.

### Requirements
1. A host computer that can run the required tools (tested on Linux x86).
2. An IcePi Zero board.
3. Python 3 installed.

### Current Features
- 50MHz VexRiscV CPU
- SDRAM controller for the onboard 32MiB SDRAM (when enabled)
- SPI Flash controller with firmware flashing support
- CPU activity LED for basic debugging
- Easy to extend for your own projects

### Install
1. Install LiteX. Follow [this guide](https://github.com/enjoy-digital/litex/wiki/Installation). I recommend creating a venv first (`python3 -m venv .venv` then `source .venv/bin/activate`).
2. Download [oss-cad-suite](https://github.com/YosysHQ/oss-cad-suite-build/releases) for your OS and place it somewhere convenient (next to your `.venv` is fine).
3. Activate both environments. See `activate.sh` for an example (adjust paths as needed).

### Build and Load Your FPGA
1. Ensure both environments are activated.
2. Make sure `icepi_zero.py` is in your current working directory.
3. Run `python icepi_zero.py --build --with-spi-flash --with-sdram`.
4. This can take a while. When it finishes, you should have a `build` folder.
5. Plug in your IcePi Zero. Use the USB-C port closest to the mini HDMI port.
6. Run `python icepi_zero.py --load`.
7. This loads the bitstream you just built.
8. Open a terminal to the BIOS. Replace the port with your serial device: `litex_term /dev/ttyUSB0`.
9. Press Enter to get the `litex>` prompt.
10. Type `reboot` to see SoC info and run the memtest.

### Loading Software
1. The example project is `software/blinky`. Make sure the LiteX BIOS is working first.
2. Compile the C code: `make -C software/blinky`.
3. Upload the code: `litex_term /dev/ttyUSB0 --kernel software/blinky/blinky.bin`.
4. The second LED should blink. The first LED stays solid to indicate CPU activity.
5. Press the button on the back (near the GPIO pins) to reset the CPU and stop the running program.

### Flashing Software
If you want the board to boot firmware automatically, follow these steps.
1. Build the gateware with autoboot enabled: `python icepi_zero.py --build --with-spi-flash --with-sdram --flash-boot-offset 0x200000`.
2. Flash the gateware: `python icepi_zero.py --flash`.
3. Compile your firmware and ensure the `.bin` is ready.
4. Flash your firmware: `python icepi_zero.py --flash-firmware software/blinky/blinky.bin --firmware-offset 0x200000`. Replace `blinky.bin` with your firmware.
5. The FPGA should restart and run the flashed code unless `litex_term` is open and has a kernel loaded.
6. With `litex_term` open, press reset and hold `Esc` to cancel autoboot and return to the `litex>` prompt.

### Troubleshooting
- `litex_term` shows no output: Verify the serial port path and permissions, and confirm baud rate is 115200.
- `litex_term: No such file or directory` or permission denied: Ensure the USB serial device exists and your user has access.
- `python icepi_zero.py --load` fails: Confirm the USB-C cable is data-capable and is plugged into the USB-C port closest to the mini HDMI port.
- Build fails early with tool errors: Re-check that both the LiteX venv and `oss-cad-suite` environment are activated.
- No `litex>` prompt after pressing Enter: Press reset and try again; confirm the bitstream loaded successfully.

### Advanced Notes (How the Code Maps to Hardware)
- Clocking: `_CRG` uses an `ECP5PLL` to derive the system clock and a 90-degree phase-shifted SDRAM clock. The SDRAM clock is routed out separately to align data sampling in the middle of the valid window.
- SDRAM: `GENSDRPHY` provides the SDR SDRAM interface. When `--with-sdram` is enabled, the external 32MiB SDRAM becomes main RAM and the integrated RAM size is set to zero.
- SPI Flash: `--with-spi-flash` enables a memory-mapped SPI NOR flash. The `--flash-boot-offset` sets the BIOS autoboot address within the SPI flash region.
- Firmware flashing: `--flash-firmware` wraps a `.bin` into a `.fbi` image (length + CRC + payload) for LiteX-compatible flashing. The `--firmware-offset` should match the autoboot offset if you want it to run at boot.
- CPU activity LED: The first user LED is driven by bus activity on the CPU instruction/data buses, stretched to make brief activity visible.
- User LEDs: LEDs 1-4 are exposed as a GPIO CSR (`leds`) for software control.
