# GATAS Connect module

GATAS Connect is the firmware service that brings additional internet traffic
to GATAS. The **GatasConnect** module handles GATAS Connect messages. Traffic
can arrive directly over Wi-Fi using **GatasConnectUDP**, or through the
[GATAS Connect mobile app](/gatas-connect-app/) over Bluetooth.

GATAS Connect can also let you choose the active aircraft profile from its web
service. This is useful when the device stores profiles for more than one
aircraft.

## Requirements

- Enable **GatasConnect** in the GATAS web interface.
- For a direct server connection, enable **GatasConnectUDP** and connect GATAS
  to Wi-Fi with internet access.
- For the app relay, connect the app to GATAS over Bluetooth and give the phone
  internet access.

See [First-time setup](/first-time-setup/) for Wi-Fi choices and
[All modules](/modules/) for the module options.

## Choose an aircraft from the web service

Open the [GATAS Connect web service](https://gatas.vantwisk.nl/) and look up
the device by its GATAS ID or configured PIN.

- A **GATAS ID** lookup does not need browser location access or a GPS fix on
  GATAS.
- A **PIN** lookup uses the browser's location and the device's GPS position
  to check proximity. Configure a PIN in **GatasConnect** if you want to use
  this lookup method. The default value `0` disables PIN lookup.

When the lookup succeeds, select the aircraft profile you want GATAS to use.

## Traffic and safety

GATAS Connect supplies additional traffic from internet sources. It depends on
the network path and server availability, so treat it as supplemental traffic
information. It does not transmit ADS-B Out from GATAS.

For GATAS Connect mobile app setup and EFB forwarding, see
[GATAS Connect app](/gatas-connect-app/).
