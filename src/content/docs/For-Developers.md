# For developers

This guide covers the firmware source, a reproducible Docker build, and the
next steps for flashing and debugging. See the
[GATAS firmware repository](https://github.com/gatasConspicuity/gatas) for the source,
release notes, CI workflow, and detailed project instructions.

## Get the source

Clone the repository with its submodules:

```sh
git clone --recurse-submodules https://github.com/gatasConspicuity/gatas.git
cd gatas/src
```

## Build with Docker

Build the image from the `src` directory:

```sh
docker build -t gatas-build .
```

Build for Pico W (RP2040):

```sh
docker run --rm \
  -e PICO_PLATFORM=rp2040 \
  -e PICO_BOARD=pico_w \
  -e BUILD_DIR_NAME=release_rp2040 \
  -v "$PWD":/opt/src \
  --entrypoint /build-entrypoint.sh \
  gatas-build
```

For Pico 2 W (RP2350), set `PICO_PLATFORM=rp2350`,
`PICO_BOARD=pico2_w`, and `BUILD_DIR_NAME=release_rp2350`.

The UF2 file is written below `pico/release_rp2040/` or
`pico/release_rp2350/` in the mounted source directory. Use
[Update firmware](/update-firmware/) to install it on GATAS.

## Native builds and tests

For a native toolchain, use the Raspberry Pi Pico SDK and FreeRTOS versions
specified by the repository's Dockerfile and workflow. Set `PICO_SDK_PATH` and
`FREERTOS_KERNEL_PATH`, then follow the current CMake configuration in
`.github/workflows/release.yml`. The CI workflow is the reference for supported
board targets and build options.

The firmware repository keeps desktop tests under `testing/` and module tests
with the source. Start with [the testing index](https://github.com/gatasConspicuity/gatas/blob/main/testing/README.md)
and the repository's CI workflow for available checks.

## Debug the device

The build command above enables UART output over USB. Open the serial device
that your operating system assigns to GATAS in a serial terminal; its name
differs across computers. For hardware debugging, use a supported CMSIS-DAP
probe with OpenOCD and GDB, following the firmware repository's current debug
configuration.

When reporting a build or device issue, include the board model, firmware
commit, build target, and relevant error output. Do not include private network
credentials or device identifiers in public reports.
