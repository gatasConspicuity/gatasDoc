# GATAS traffic awareness

GATAS is a configurable traffic-awareness system for general aviation. It combines radio hardware
and firmware to receive nearby aircraft, transmit supported conspicuity protocols, and share traffic
with an electronic flight bag (EFB). You can build a GATAS device, install its firmware, and use the
free GATAS Connect companion app on Android or iPhone.

## Hardware and firmware

GATAS firmware runs on Raspberry Pi RP2040 and RP2350 boards. The radio hardware determines which
protocols a build can use: supported configurations transmit and receive OGN, FLARM, ADS-L, and
FANET. GATAS Pulse is a single-transceiver build; other supported designs can use multiple radios.

ADS-B is receive-only. A compatible 1090 MHz LR2021 radio can receive it directly. GATAS can also
receive additional ADS-B traffic through GATAS Connect when the device or phone has internet access.
A Dump1090 TCP input is available for development and testing. GATAS does not transmit ADS-B.

The OpenAce firmware is open source. It provides the device web interface, aircraft profiles, radio
scheduling, and data output. It can send traffic to compatible EFBs over GDL90 on Wi-Fi or
Bluetooth, or NMEA over Bluetooth or TCP on Wi-Fi. An optional BMP280 or BMP580 pressure sensor
supplies measured pressure altitude for reports that support it. Nearby ADS-B reports can also
provide a pressure-altitude estimate when suitable data is available.

## GATAS Connect app

The GATAS Connect app is currently free for [Android (APK releases)](https://github.com/gatasConspicuity/gatasConnectApp/releases)
and [iPhone (public TestFlight beta)](https://testflight.apple.com/join/W2fBwwsR). It connects to
GATAS over Bluetooth, shows traffic radar and METAR weather, and can forward GDL90 to an EFB
running on the same phone or tablet. When the phone has internet access, the app can relay
additional traffic to GATAS.

- ![GATAS Connect device overview on iPhone](/images/gatas-connect-app/overview.png)
- ![GATAS Connect traffic radar on iPhone](/images/gatas-connect-app/radar.png)

These simulator screenshots use synthetic demonstration data, not live traffic or weather. See the
[app guide](/gatas-connect-app/) for platform requirements, downloads, and setup details.

## Start here

- [Build GATAS Pulse](/pulse-builder-guide/) for parts, assembly, and wiring.
- [Install firmware](/firmware-install/) on a Pico for the first time.
- [First-time setup](/first-time-setup/) to connect Wi-Fi, an EFB, and optional GATAS Connect traffic.
- [Connect a BMP280](/bmp280/) for onboard pressure-altitude measurements.
- [Update firmware](/update-firmware/) on a device that is already running.

## Learn more

- [GATAS Connect firmware module](/gatas-connect/) and the
  [GATAS Connect mobile app](/gatas-connect-app/)
- [All modules explained](/modules/)
- [Frequently asked questions](/faq/)
- [For developers](/developers/)

GATAS is an additional traffic-awareness aid. It is not a replacement for certified navigation
equipment, visual lookout, or other required sources of flight information. Follow local aviation
rules and your equipment's approved operating guidance.
