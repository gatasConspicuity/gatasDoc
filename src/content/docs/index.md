# GATAS traffic awareness

GATAS is a configurable traffic-awareness system for general aviation. It combines radio hardware
and firmware to receive nearby aircraft, transmit supported conspicuity protocols, and share traffic
with an electronic flight bag (EFB). You can build a GATAS device, install its firmware, and use the
free GATAS Connect companion app on Android or iPhone.

## Hardware and firmware

GATAS firmware runs on Raspberry Pi RP2040 and RP2350 boards. GATAS Pulse is a single-transceiver
build; other supported designs can use multiple radios. The firmware provides the device web
interface, aircraft profiles, radio scheduling, and data output.

## Radio protocols

| Protocol | Transmit | Receive | Notes |
| --- | :---: | :---: | --- |
| OGN | Yes | Yes | Shares radio airtime with other enabled protocols. |
| FLARM | Yes | Yes | FLARM 2024 protocol support. |
| ADS-L | Yes | Yes | Supports ADS-L Issue 2, including groundstation uplink. |
| FANET | Yes | Yes | Transmission and reception depend on aircraft and radio configuration. |
| ADS-B | No | Yes | Direct 1090 MHz reception with a compatible LR2021, or via GATAS Connect or Dump1090. |

Enabled protocols share radio airtime. The adaptive scheduler can give more receive slots to
protocols that are currently seeing traffic. Actual radio support depends on the fitted transceiver,
antenna path, and board configuration.

In ADS-L groundstation mode, GATAS can transmit its groundstation position and relay up to 10 nearby
aircraft as ADS-L Issue 2 uplink frames. Eligible traffic can come from radio reception or GATAS
Connect.

ADS-B is receive-only. A compatible 1090 MHz LR2021 radio can receive it directly. GATAS can also
receive additional ADS-B traffic through GATAS Connect when the device or phone has internet access.
A Dump1090 TCP input is available for development and testing. GATAS does not transmit ADS-B.

An optional BMP280 or BMP580 pressure sensor supplies measured pressure altitude for reports that
support it. Nearby ADS-B reports can also provide a pressure-altitude estimate when suitable data is
available.

## Communication and EFB connections

| Service | Connection | Data |
| --- | --- | --- |
| GDL90 service with GDLoverUDP | UDP over Wi-Fi | GDL90 traffic and ownship reports, with pressure altitude when available and configurable MSL fallback. |
| GATAS Connect | Bluetooth or UDP over Wi-Fi | GATAS traffic stream; Bluetooth clients can also subscribe to GDL90 when enabled. |
| DataPort with Bluetooth or AirConnect | Bluetooth or TCP over Wi-Fi | NMEA navigation and traffic sentences supported by the selected configuration. |

Wi-Fi GDL90 and GATAS Connect Bluetooth output can operate at the same time. Bluetooth GDL90 is
carried in the GATAS COBS stream for subscribed clients; it is not a raw serial GDL90 connection.
See [First-time setup](/first-time-setup/) for connection settings.

## Tested electronic flight bags

The following connection combinations have been checked by the project. Compatibility can depend
on the EFB version and its device connection settings.

| EFB | GDL90 over Wi-Fi | Bluetooth | NMEA over Wi-Fi | Notes |
| --- | :---: | :---: | :---: | --- |
| SkyDemon | Yes | Yes | Yes | Regularly tested in flight. |
| EasyVFR 4 | Yes | — | — | GDL90 connection tested. |
| ForeFlight | Yes | — | — | Uses the supported extended GDL90 specification and auto-discovery. |
| XTrack | — | Yes | — | Bluetooth connectivity tested. |
| Air Navigation | Yes | — | — | Connectivity tested. |
| SeeYou Navigator | — | Yes | — | GPS and traffic targets shown. |

## GATAS Connect and GATAS Server

The GATAS Connect app is currently free for [Android (APK releases)](https://github.com/gatasConspicuity/gatasConnectApp/releases)
and [iPhone (public TestFlight beta)](https://testflight.apple.com/join/W2fBwwsR). It connects to
GATAS over Bluetooth, shows traffic radar and METAR weather, and can forward GDL90 to an EFB
running on the same phone or tablet. When the phone has internet access, the app can relay
additional traffic to GATAS and connected EFBs through GATAS Server. GATAS can also connect to the
server directly over Wi-Fi using the GATAS Connect firmware modules. Internet-sourced traffic can
include ADS-B and MLAT-derived positions; coverage depends on upstream data and network access. See
the [GATAS Connect module guide](/gatas-connect/) for the Wi-Fi setup.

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
