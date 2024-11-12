# Configuring the Raspberry Pi Zero WH as a bridge to the PVS5x

From [Scott Gruby's blog](https://blog.gruby.com/2020/04/28/monitoring-a-sunpower-solar-system).

## Components

- Raspberry Pi Zero WH with pre-soldered GPIO headers
- Wavehare Ethernet/USB HUB HAT Expansion Board for Zero WH
- [PiSugar 3](https://github.com/PiSugar/PiSugar/wiki/PiSugar-3-Series) UPS

## Assemble

- Physically install PiSugar 3 and Wavehare Ethernet/USB HUB HAT on the RPi Zero WH
- Note that power should be provided through the USB-C port on the PiSugar3 from now on.

## Setup Zero WH Proxy

1. Download the [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/)
2. Select the Raspbian Lite image.
3. Write the image to an SD card.
4. Create a file called `wpa_supplicant.conf` at the root of the image with the following:

```

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
  ssid="<Name of your WiFi>"
  psk="<Password for your WiFi>"
}

```
5. Add a file called `ssh` at the root of the image. This file should be empty.
6. Assign a static IP address mapping on your router for the Pi.
7. ~Boot the Raspberry Pi. Login using username: pi password: raspberry~ (use the disk imager to set up a custom password; keep username `pi`)
8. Update the OS using the following command

```
sudo apt-get update
```

9. Install `ha-proxy`

```
sudo apt-get install haproxy
```

10. ~Modify `/etc/dhcpcd.conf` by adding the following so that the Ethernet going to the PVS6 doesn’t attempt to setup a gateway. If this happens, the Pi no longer responds over WiFi.~

**The latest install of RPi OS seems to use Network Manager.**

Here’s a summary of the steps we took to configure the Raspberry Pi so that `eth0` (Ethernet) does not set a default gateway, ensuring `wlan0` (Wi-Fi) is used as the primary route:

10.1. Identify Active Network Manager

- We began by checking for the presence of `dhclient` and `dhcpcd` (common DHCP clients for managing network connections) and found neither was actively managing the network.

- We then identified that `NetworkManager` was installed, enabled, and running by verifying with:


```
sudo systemctl status NetworkManager

```

  10.2. Locate NetworkManager Configuration Files

  - We checked `/etc/NetworkManager/system-connections/` for existing configuration files and found a Wi-Fi configuration (`preconfigured.nmconnection`), but no dedicated file for the Ethernet interface `eth0`.



11. Add the following to /etc/haproxy/haproxy.cfg:

```
frontend http-in
    bind *:80
    default_backend backend_servers

backend backend_servers
    server sv1 172.27.153.1:80

listen stats
    bind *:8080
    stats enable
    stats uri /
    stats refresh 10s
    stats admin if LOCALHOST
````

12. Reboot the Pi.

Now when you issue HTTP calls to the Pi, they’ll goto the PVS5x.

# Install PiSugar 3 utilities

From [PiSugar 3 Series](https://github.com/PiSugar/PiSugar/wiki/PiSugar-3-Series).

## Software installation

Run the following on the RPi:

```
wget https://cdn.pisugar.com/release/pisugar-power-manager.sh
bash pisugar-power-manager.sh -c release
```

After the installation is finished, manage the battery by visiting http://<your raspberry ip>:8421 in your browser. (e.g. `http://cherrypi.local:8421`

## Utility installation
