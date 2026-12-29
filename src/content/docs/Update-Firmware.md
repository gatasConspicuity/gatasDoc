# Update firmware

Use this guide to install a firmware release on a GATAS device that is already
running. You need the matching `.uf2` file and a USB data cable connected to the
Pico's **microcontroller USB port**.

> **Before upgrading**
>
> Read the release notes for the version you plan to install. Some upgrades
> require configuration changes. For example, the firmware repository notes
> that the 4.0 upgrade requires manual reconfiguration and cannot import legacy
> JSON profiles. Keep your current settings available for reference.

## Download the matching release

1. Open the [latest GATAS firmware release](https://github.com/gatasConspicuity/gatas/releases/latest).
2. Download the file for your Pico:
   - Pico W (RP2040): `GATAS_rp2040.uf2`
   - Pico 2 W (RP2350): `GATAS_rp2350-arm-s.uf2`

## Put GATAS into firmware mode

1. Open the GATAS web interface and select **Aircraft**.
2. In **Device actions**, choose **Upload firmware**.
3. Connect the computer to the Pico's **microcontroller USB port** if it is
   not connected already.
4. Confirm with **Start firmware mode**. The Pico should appear as an `RPI-RP2`
   drive.

## Install and verify

1. Copy the downloaded `.uf2` file onto the `RPI-RP2` drive. Do not open or
   rename it.
2. Wait for the Pico to restart and for the drive to disappear.
3. Reconnect to GATAS and check the version and configuration in the web
   interface. Complete any configuration steps listed in the release notes.

If the drive does not appear, use the Pico's **BOOTSEL** button and follow
[Install firmware](/firmware-install/). Use a USB cable that supports data.
