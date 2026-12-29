# GATAS modules

GATAS firmware is split into modules for networking, GPS, radio protocols,
traffic processing, and EFB output. Open **Modules** in the web interface to
see which modules are running and which can be configured, enabled, or disabled.

Most users only need to configure modules for hardware or features they use.
Keep the standard modules enabled unless a guide for your hardware says
otherwise. Some modules depend on others; the notes below call out common pairs.

## Network and GATAS Connect

| Module | What it does | When to use it |
| --- | --- | --- |
| `WifiService` | Connects to saved Wi-Fi networks and provides a fallback access point. | Used for Wi-Fi and the web interface. Add your hotspot or router under **Client Configuration**. |
| `Webserver` | Hosts the GATAS configuration interface. | Needed to configure GATAS through a browser. |
| `Bluetooth` | Provides Bluetooth connectivity for supported GATAS data and app connections. | Keep enabled when using GATAS Connect or Bluetooth EFB output. |
| `GatasConnect` | Handles GATAS Connect messages. | Enable for the GATAS Connect server or companion app route. |
| `GatasConnectUDP` | Sends and receives GATAS Connect messages over UDP. | Enable only for a direct server connection over Wi-Fi. |

See [First-time setup](/first-time-setup/) and
[GATAS Connect module](/gatas-connect/) for setup details.

## GPS and aircraft tracking

| Module | What it does | When to use it |
| --- | --- | --- |
| `GpsDecoder` | Parses GPS data and publishes ownship position and timing. | Required for GPS-based position. |
| `Quectel76` | Supports the Waveshare L76B GPS module used in GATAS Pulse. | Enable for a Pulse build with this GPS. Older firmware called this module `L76B`. |
| `UbloxM8N` | Supports the u-blox M8N GPS module. | Enable for hardware using this GPS. Do not enable both GPS hardware modules unless your build is designed for it. |
| `StaticGPS` | Supplies a configured fixed position for a stationary installation. | Use only when the device has no GPS receiver and is installed at a fixed location. |
| `AircraftTracker` | Tracks received aircraft and maintains their reported positions. | Core traffic processing. Its configuration includes optional DDB lookups and display settings. |
| `PicoRtc` | Maintains device timing used by GPS and radio scheduling. | Core timing module. |

## Radio protocols

| Module | What it does |
| --- | --- |
| `Ogn1` | Sends and receives OGN frames. |
| `Flarm` | Sends and receives FLARM frames. |
| `ADSL` | Sends and receives ADS-L frames. Groundstation mode can relay nearby traffic over ADS-L O-Band. |
| `Fanet` | Sends and receives FANET frames when supported by the installed radio hardware and configuration. |
| `Sx1262_X` and `Lr2021_X` | Control the corresponding radio hardware. Available instances depend on the hardware profile. |
| `RadioTunerRx` and `RadioTunerTx` | Schedule radio reception and transmission. |
| `RxDataFrameQueue` | Queues received radio frames for processing. |

Protocol availability and transmission depend on the radio hardware, firmware
configuration, and local regulations. See the [Pulse builder's guide](/pulse-builder-guide/)
for the single-radio build.

## EFB and external traffic input

| Module | What it does | Dependency or note |
| --- | --- | --- |
| `DataPort` | Produces NMEA data for compatible clients. | Used by Bluetooth and `AirConnect`. |
| `AirConnect` | Sends NMEA data over TCP. | Listens on port `2000`. |
| `Gdl90Service` | Builds GDL90 traffic messages. | Enable with `GDLoverUDP` for network output. |
| `GDLoverUDP` | Sends GDL90 messages over UDP. | ForeFlight clients can be discovered automatically; other clients may need a configured address. |
| `SerialADSB` | Receives ADS-B messages from supported serial hardware. | Requires `ADSBDecoder`; hidden from the normal Modules list. |
| `Dump1090Client` | Receives ADS-B messages from a Dump1090 service. | Requires `ADSBDecoder` and a reachable Dump1090 server. |
| `ADSBDecoder` | Decodes ADS-B messages from a supported input, including an LR2021 with 1090 MHz reception. | Enable when using a supported ADS-B input source. |

For network EFB output, configure the destination in **GDLoverUDP** if it is
not discovered automatically. See [First-time setup](/first-time-setup/) for
the connection choices.

## Pressure sensors

| Module | What it does | When to use it |
| --- | --- | --- |
| `Bmp280` | Reads pressure from a BMP280 sensor. | Enable when a supported BMP280 is installed. See [Connect a BMP280](/bmp280/). |
| `Bmp580` | Reads pressure from a BMP580 sensor over I²C. | Enable only when a supported BMP580 is installed. |

## Reading module status

Use a module's **Monitor** action to inspect its current status and available
counters. A nonzero error counter means the module recorded an error event; it
does not by itself show whether the device is currently working. Check the
module's live status and the affected data path before drawing a conclusion.
