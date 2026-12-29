# Install firmware

Use this guide to flash GATAS firmware onto a Raspberry Pi Pico W (RP2040) or
Pico 2 W (RP2350) for the first time. You need the matching `.uf2` firmware
file and a USB cable that carries data.

## Download the correct firmware

1. Open the [latest GATAS firmware release](https://github.com/gatasConspicuity/gatas/releases/latest).
2. Download the file for your board:
   - Pico W: `GATAS_rp2040.uf2`
   - Pico 2 W: `GATAS_rp2350-arm-s.uf2`
3. Keep the downloaded file somewhere easy to find.

## Flash the Pico

1. Disconnect the Pico from USB.
2. Press and hold **BOOTSEL** on the Pico, then connect it to your computer
   with the USB cable.
3. Release **BOOTSEL** after the `RPI-RP2` drive appears.
4. Copy the matching `.uf2` file onto the `RPI-RP2` drive. Do not open or
   rename the file.
5. Wait for the Pico to restart. The drive disappears when flashing is
   complete.

![Holding BOOTSEL while connecting a Pico to USB](/images/Pico-bootsel.png)

## Verify the installation

After the Pico restarts, open the GATAS Wi-Fi network or connect GATAS to a
configured Wi-Fi network, then open the web interface. Follow
[First-time setup](/first-time-setup/) to configure the device.

If the `RPI-RP2` drive does not appear, try a known data-capable USB cable and
repeat the steps. Some USB cables provide power only.
