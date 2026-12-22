# GATAS Connect mobile app

GATAS Connect is the companion app for Android and iPhone. It connects to a
GATAS device over Bluetooth and provides traffic, weather, aircraft and device
controls. An Apple Watch app can remotely control a paired iPhone session.

The **GatasConnect** firmware module and the **GATAS Connect** mobile app work
together but are different parts of the system. See the [GATAS Connect module
setup](/gatas-connect/) for the firmware module and internet traffic relay.

## What the app does

- **Home:** Find and connect to a GATAS, choose an aircraft, change Wi-Fi mode,
  and open device actions.
- **Radar:** View traffic from GATAS and the app's enabled internet sources.
  Radar orientation, range and traffic alerts can be adjusted in the app.
- **METAR:** Search for weather by station code or nearby the current position.
- **EFB output:** Forward GDL90 traffic to a compatible EFB on the same phone or
  tablet at `127.0.0.1:4000`. This works independently of the app radar display.
- **Phone barometer:** Send pressure measured by the phone to GATAS as an
  alternative to an onboard BMP280. Enable it from Home after connecting.

The app also has a **Start without GATAS** mode. It uses the phone's GPS and can
receive internet traffic directly. This mode requires an aircraft profile with
an ICAO address and server support for COBS fleet privacy. The session runs on
the phone and does not connect to GATAS hardware.

## Getting started

1. Install GATAS firmware and configure the device's network and Bluetooth. For
   internet-sourced traffic, connect GATAS to a network with internet access;
   an in-flight phone hotspot is a common option. See [First-time setup](/first-time-setup/).
2. Install and open GATAS Connect on the phone or tablet.
3. On **Home**, tap **Find new GATAS** and select your device. Previously saved
   devices appear on Home when the app is disconnected.
4. Choose an aircraft with **Change Aircraft** if needed, then open **Radar**,
   **METAR**, or your EFB.

The app requires Android 7.0 or newer, or iOS 18 or newer. The Apple Watch app
requires watchOS 10 or newer and a paired iPhone; the iPhone handles the GATAS
Bluetooth connection and internet traffic relay.

## Downloads and screenshots

See the [GATAS Connect app repository](https://github.com/gatasConspicuity/gatasConnectApp)
for current releases, platform availability, and the complete feature guide.
Browse the [interactive app screenshot gallery](https://gatasConspicuity.github.io/gatasConnectApp/)
to see current iPhone, Android, tablet and Apple Watch screens.
