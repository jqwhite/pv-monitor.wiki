# Configuring the Raspberry Pi Zero WH as a bridge to the PVS5x

From [Scott Gruby's blog](https://blog.gruby.com/2020/04/28/monitoring-a-sunpower-solar-system).

## Components

- Raspberry Pi Zero WH with pre-soldered GPIO headers
- Wavehare Ethernet/USB HUB HAT Expansion Board for Zero WH
- [PiSugar 3](https://github.com/PiSugar/PiSugar/wiki/PiSugar-3-Series) UPS

 

## setup RPi Zero WH to act as a proxy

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

10. Modify `/etc/dhcpcd.conf` by adding the following so that the Ethernet going to the PVS6 doesn’t attempt to setup a gateway. If this happens, the Pi no longer responds over WiFi.

```
interface eth0
nogateway
```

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