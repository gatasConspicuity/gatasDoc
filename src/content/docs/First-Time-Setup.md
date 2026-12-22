# First-time setup

Use this guide to connect GATAS to a network, choose how your electronic flight
bag (EFB) receives data, and optionally configure a fixed groundstation. It is a
how-to guide for a GATAS device with firmware installed.

If you have not installed firmware yet, follow [Install firmware](/firmware-install/).

## Choose a network setup

| Setup | How GATAS connects | EFB connection | GATAS internet access |
| --- | --- | --- | --- |
| Phone hotspot | GATAS joins the phone's hotspot | GATAS Connect app over Bluetooth, or an EFB connection supported by your setup | Yes, while the hotspot has internet |
| Mobile router | GATAS joins the router's Wi-Fi | EFB and phone can use the router; GATAS Connect app can also connect over Bluetooth | Yes, while the router has internet |
| GATAS access point | Phone or EFB joins the GATAS Wi-Fi network | Connect an EFB using a supported GATAS data connection | No direct internet route through the access point; the app can relay traffic over Bluetooth |

For in-flight use, a phone hotspot is a simple choice when the phone can also
run [GATAS Connect](/gatas-connect-app/). Use a mobile router when the phone,
EFB, and GATAS should share one Wi-Fi network. The GATAS access point is useful
for a local connection when no other Wi-Fi network is available.

## Open the GATAS web interface

1. Power on GATAS. If it cannot join a configured Wi-Fi network, it starts its
   own access point.
2. Connect your phone, tablet, or computer to the GATAS Wi-Fi network. With the
   default configuration, its name is `GATAS` and its password is
   `12345678`. If these values have been changed, use the configured values.
3. Open `http://192.168.1.1` in a browser. When GATAS is connected to your
   regular network, you can also try `http://gatas.local`.

> **Warning**
>
> The GATAS access point provides a local connection and does not route internet
> traffic. Set a private password in **WifiService** if you keep this access
> point available.

## Connect GATAS to Wi-Fi

1. In the web interface, open **Modules** and choose **Configure** for
   **WifiService**.
2. Under **Client Configuration**, enter the Wi-Fi name (SSID) and password for
   the network GATAS should join. You can save more than one network, for
   example a home network and a phone hotspot.
3. Save the WifiService settings. GATAS tries the configured client networks
   and starts its access point when it cannot connect to any of them.

For a phone hotspot, make sure it provides 2.4 GHz Wi-Fi. On iPhone, enable
**Maximize Compatibility**. Keep the hotspot settings page open while GATAS
tries to connect if the phone does not accept the connection automatically.

## Enable GATAS Connect traffic

GATAS Connect can receive additional traffic over the internet. GATAS needs an
internet connection for its direct UDP route. The companion app can also relay
traffic over Bluetooth while the phone itself has internet access.

1. In **Modules**, enable **GatasConnect** if it is not already enabled.
2. To use the direct UDP route, also enable **GatasConnectUDP**. This route
   requires GATAS to be connected to an internet-enabled Wi-Fi network.
3. Open **Configure** for **GatasConnect** only if you want to set a PIN for
   the GATAS Connect aircraft-selection website. A PIN is optional; the default
   value `0` disables PIN lookup.
4. If using the companion app, pair it with GATAS over Bluetooth. See
   [GATAS Connect app setup](/gatas-connect-app/).

![GatasConnect enabled in the Modules list](/images/First-Time-Setup/image-1.png)

For the module's web setup and aircraft selection, see
[GATAS Connect module](/gatas-connect/).

## Choose how the EFB receives data

Use the connection supported by your EFB and device:

- **GATAS Connect app:** Connect the app to GATAS over Bluetooth. The app can
  forward GDL90 data to a compatible EFB running on the same phone or tablet.
  See [the app guide](/gatas-connect-app/).
- **GATAS Wi-Fi:** Connect the EFB to the same network as GATAS, or to the
  GATAS access point, when your EFB supports GDL90 over UDP. The access point
  itself does not provide internet access. Check the
  [GDL90 module settings](/modules/) if you need to configure the EFB's network
  address.
- **Bluetooth NMEA:** Use a Bluetooth NMEA connection if your EFB supports it
  and that is the data format you need.

## Configure a fixed groundstation (optional)

Groundstation mode is for a GATAS installed at a fixed site. It enables the
groundstation behavior, including ADS-L uplink of nearby traffic. Configure the
network first if the site will use internet-sourced traffic.

1. Open **Aircraft** and edit the aircraft profile used by the device.
2. Enable **Ground Station**. The groundstation option and its
   **Height above GATAS (m)** setting appear in the aircraft configuration.
3. Set the height only when the stationary antenna or object is mounted above
   the GATAS device. Enter that vertical difference in metres; it is not the
   airfield elevation.
4. Save the aircraft profile, then click **Flash** in the web interface to
   store the configuration.

## Check the setup

- Confirm the web interface reports **Connected** and that GATAS is on the
  intended Wi-Fi network, or that its access point is available for a local
  connection.
- Confirm the **GatasConnect** module is enabled. If you chose the direct UDP
  route, confirm **GatasConnectUDP** is enabled too.
- Connect the EFB using the selected Bluetooth or Wi-Fi data path and confirm
  that it receives GATAS data.

For a hardware pressure sensor, continue with [Connect a BMP280](/bmp280/).
