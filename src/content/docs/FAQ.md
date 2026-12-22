# Frequently asked questions

## What is GATAS?

GATAS is an open-source conspicuity device for general aviation. It can
receive and transmit supported radio protocols and forward traffic to
compatible electronic flight bags (EFBs). GATAS Connect can add traffic from
internet sources when a network path is available.

## How do I open the web interface?

When connected to the GATAS access point, open `http://192.168.1.1`. The
default access point name is `GATAS` and the default password is `12345678`.
If GATAS is on your local Wi-Fi network, try `http://gatas.local` or find its
address in your router's connected-device list.

For setup steps, see [First-time setup](/first-time-setup/).

## How do I find GATAS's address on my Wi-Fi network?

Try `http://gatas.local` first. If that does not work, check the router's
connected-device list or the device's startup messages in a serial terminal.
Addresses assigned by a router can change, so use the current address shown by
the router.

## What does the status LED pattern mean?

The pattern combines GPS and Wi-Fi status:

- A repeating pattern about once per second indicates a GPS fix; a slower
  pattern indicates that a fix has not been obtained.
- One short flash indicates a Wi-Fi client connection.
- Two short flashes indicate that GATAS is running as an access point.
- Three short flashes indicate that Wi-Fi is not connected while GATAS scans
  for networks.

The same Wi-Fi pattern repeats more slowly while GPS has no fix.

## What is DDB?

DDB is the [OGN aircraft database](https://ddb.glidernet.org/). When enabled in
**AircraftTracker**, GATAS can use it to look up callsigns for some aircraft
that do not broadcast one in their radio protocol. The database may be
incomplete or out of date, so treat returned registrations as an aid to
identification, not a verified identity.

## Why does GATAS not start its access point when my phone hotspot is off?

GATAS tries its configured Wi-Fi networks and may retry or scan before it
switches to access point mode. Restore the hotspot and allow GATAS time to
reconnect. If you need the access point immediately, use **Start access point**
under **Actions** in the web interface.

## Can an iPhone hotspot connect GATAS to a separate EFB device?

An iPhone hotspot may isolate connected devices, so a separate iPad or EFB may
not receive GDL90 from GATAS over that hotspot. Use a mobile router, or use
Bluetooth if your EFB supports the data format GATAS provides. The GATAS
Connect app can also forward GDL90 to a compatible EFB running on the same
phone or tablet. See [GATAS Connect app](/gatas-connect-app/).

## Why does my EFB not receive GDL90 over Wi-Fi?

Check that **Gdl90Service** and **GDLoverUDP** are enabled. ForeFlight can be
discovered automatically. Other EFBs may need their IP address configured in
**GDLoverUDP**. Make sure the EFB and GATAS are on a network that permits UDP
traffic between them. See [All modules](/modules/) for the output modules.

## What do the large and small dots in the protocol monitor mean?

The dots show radio activity for the protocol timing slots: a large dot marks
a received packet, and a small dot marks a slot where no packet was received.
They help inspect reception; they do not by themselves confirm that every
radio or transmission setting is correct.
