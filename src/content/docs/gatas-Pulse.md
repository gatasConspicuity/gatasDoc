# Build GATAS Pulse

GATAS Pulse is a single-transceiver GATAS build based on a Raspberry Pi Pico W
or Pico 2 W and Waveshare radio and GPS modules. This tutorial covers the parts,
case, assembly, and first firmware install. Follow the wiring diagram as the
authority for battery and power connections.

![Assembled GATAS Pulse in an Aquila A210](/images/gatas-Pulse/1.png)

## Parts and tools

The build shown here uses these parts. Supplier links are examples; check the
part description and board revision before ordering.

| Part | Notes |
| --- | --- |
| Raspberry Pi Pico W or Pico 2 W | Use a Wi-Fi model. The illustrated build uses a Pico 2 W. |
| 40-pin male header | Solder to the Pico if headers are not fitted. |
| Waveshare L76B GPS module | Includes a GPS antenna. |
| Waveshare SX1262 radio module | Single radio module for the Pulse build. |
| TP4056 USB-C Li-ion charger | Use the protected charger board shown in the build. |
| 18650 Li-ion cell and holder | Check cell and holder polarity before wiring. |
| Toggle switch and SMA antenna | Match the connectors to the case and radio module. |
| Optional terminal blocks, GPS antenna, LED and resistor | Refer to the build images and wiring diagram. |

See the [example component links and photos](/images/gatas-Pulse/2.png) and
[GATAS source repository](https://github.com/gatasConspicuity/gatas) for current build
files. Prices and stock change, so this guide does not list prices.

You will also need a soldering iron, solder, wire cutters, small wires,
heat-shrink tubing, and a USB data cable. A breadboard or soldering jig can
help keep the header pins straight. Printing the case requires a 3D printer and
filament suitable for the expected temperature.

## 1. Prepare the case

Get the current case files from the
[firmware repository's enclosure directory](https://github.com/gatasConspicuity/gatas/tree/main/enclosure).
Open the provided model or mesh in your slicer and check that it matches the
hardware revision you are assembling. Print the case parts and clean up any
material that would prevent the boards, charger, switch, or connectors from
seating correctly.

## 2. Fit and inspect the Pico headers

1. Insert the 40-pin header into the Pico or a breadboard so it stays square.
2. Tack one corner pin, check that the header is straight, and adjust it before
   soldering the remaining pins.
3. Inspect the joints and check for solder bridges between adjacent pins.

![Aligning the Pico header pins](/images/gatas-Pulse/3.png)
![Checking the header is square](/images/gatas-Pulse/4.png)
![Soldered Pico headers](/images/gatas-Pulse/13.png)

## 3. Prepare the charger and case hardware

Fit the optional terminal blocks to the charger board if you are using them.
Mount the SMA connector and switch in the case. Keep the Pico, GPS, radio, and
charger unpowered while assembling and soldering.

![Terminal blocks on the charger board](/images/gatas-Pulse/5.png)
![Terminal block spacer](/images/gatas-Pulse/6.png)

## 4. Stack the modules

1. Fit the Pico, GPS, and SX1262 modules in the order and orientation shown in
   the assembly photos. Match the USB connector direction on each board.
2. Set the GPS and radio module switches to **ON**.
3. Seat the charger and modules in the case without pinching wires or forcing
   the boards into place.

![Stacked Pico, GPS, and SX1262 modules](/images/gatas-Pulse/8.png)
![GATAS Pulse case assembly](/images/gatas-Pulse/9.png)

## 5. Wire the power circuit

Use this diagram for the cell, charger, switch, Pico power, and optional LED
connections. Check each connection and polarity against the diagram before
installing the battery. Do not rely on wire colour alone.

![GATAS Pulse battery, charger, switch, and Pico wiring diagram](/images/gatas-Pulse/14.png)

The LED is optional. Do not add a PPS connection unless you are also prepared
to configure the GPS module for the matching hardware setup.

## 6. Install firmware and check the build

1. Follow [Install firmware](/firmware-install/) for the Pico model you built.
2. Connect to GATAS and complete [First-time setup](/first-time-setup/).
3. Confirm that the GPS gets a fix and that the web interface reports the
   expected modules. The Waveshare L76B GPS uses the **Quectel76** module
   (called **L76B** on older firmware). If a BMP280 is fitted, follow the
   [BMP280 wiring guide](/bmp280/).

Keep the battery according to the cell manufacturer's storage and charging
guidance. For additional help, use the
[GATAS repository](https://github.com/gatasConspicuity/gatas) or the
[GATAS Discord community](https://discord.gg/J6mXTcWndS).
