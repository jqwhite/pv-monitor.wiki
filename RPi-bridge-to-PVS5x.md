# Configuring the Raspberry Pi Zero WH as a bridge to the PVS5x

From [Scott Gruby's blog](https://blog.gruby.com/2020/04/28/monitoring-a-sunpower-solar-system).

## Components

- Raspberry Pi Zero WH with pre-soldered GPIO headers
- Wavehare Ethernet/USB HUB HAT Expansion Board for Zero WH
- [PiSugar 3](https://github.com/PiSugar/PiSugar/wiki/PiSugar-3-Series) UPS

## Assemble

- Physically install PiSugar 3 and Wavehare Ethernet/USB HUB HAT on the RPi Zero WH
- Note that power should be provided through the USB-C port on the PiSugar3 from now on.

## Setup HAProxy on the RPi Zero WH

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

***

**The latest install of RPi OS seems to use Network Manager** (not `dhcpcd`).

Here’s a summary of the steps we took to configure the Raspberry Pi so that `eth0` (Ethernet) does not set a default gateway, ensuring `wlan0` (Wi-Fi) is used as the primary route:

10.1. Identify Active Network Manager

- We began by checking for the presence of `dhclient` and `dhcpcd` (common DHCP clients for managing network connections) and found neither was actively managing the network.

- We then identified that `NetworkManager` was installed, enabled, and running by verifying with:

```
sudo systemctl status NetworkManager
```

10.2. Locate NetworkManager Configuration Files

We checked `/etc/NetworkManager/system-connections/` for existing configuration files and found a Wi-Fi configuration (`preconfigured.nmconnection`), but no dedicated file for the Ethernet interface `eth0`.

10.3. Create a Custom Configuration for `eth0`

- Since no Ethernet configuration file existed, we created a new file called `eth0.nmconnection` to specify settings for `eth0`:

```
sudo nano /etc/NetworkManager/system-connections/eth0.nmconnection
```

- In this file, we configured`eth0` to use DHCP for IP assignment (`method=auto`) but to avoid setting a default route (`never-default=true)`:

```
[connection]
id=eth0
type=ethernet
interface-name=eth0
autoconnect=true

[ethernet]
mac-address-blacklist=

[ipv4]
method=auto
never-default=true

[ipv6]
method=ignore
```

10.4. Set Permissions and Restart `NetworkManager`

- `NetworkManager` requires connection files to have strict permissions, so we set `eth0.nmconnection` to `600` (readable and writable only by `root`):

```
sudo chmod 600 /etc/NetworkManager/system-connections/eth0.nmconnection

```

- We then restarted NetworkManager to apply the new configuration:

```
sudo systemctl restart NetworkManager

```

10.5. Verify Routing Table

Finally, we verified the routing table with ip route to confirm the configuration:

```
ip route
```

The output shows that only `wlan0` had a default route, confirming that no default route was set for `eth0`. This setup ensures that `wlan0` is used as the primary network route while `eth0` can still connect locally.

```
pi@cherrypi:/etc/NetworkManager/system-connections $ ip route
default via 192.168.4.1 dev wlan0 proto dhcp src 192.168.4.74 metric 600 
192.168.4.0/22 dev wlan0 proto kernel scope link src 192.168.4.74 metric 600 
pi@cherrypi:/etc/NetworkManager/system-connections $ 
```

10.6 Result

The Ethernet interface `eth0` is now configured without a default route, allowing `wlan0` to handle all default routing, as desired. This setup is ideal for scenarios where you want the Wi-Fi connection to act as the main gateway while still utilizing Ethernet for local connections.

***



11. Add the following to `/etc/haproxy/haproxy.cfg`:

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
    stats admin if { src 127.0.0.1 }
    stats auth <my_username>:<my_password>  # Replace with a secure username and password
````

12. Restart the HAProxy Service:

After updating the `systemd` service or creating the script, restart `HAProxy` to apply the new configuration:

```
sudo systemctl daemon-reload
sudo systemctl restart haproxy
```

Results in

```
pi@cherrypi:/etc/haproxy $ sudo nano haproxy.cfg 
pi@cherrypi:/etc/haproxy $ sudo systemctl daemon-reload
pi@cherrypi:/etc/haproxy $ sudo systemctl restart haproxy
pi@cherrypi:/etc/haproxy $ sudo systemctl status  haproxy
● haproxy.service - HAProxy Load Balancer
     Loaded: loaded (/lib/systemd/system/haproxy.service; enabled; preset: enabled)
     Active: active (running) since Tue 2024-11-12 11:19:21 MST; 6s ago
       Docs: man:haproxy(1)
             file:/usr/share/doc/haproxy/configuration.txt.gz
   Main PID: 5875 (haproxy)
      Tasks: 2 (limit: 387)
        CPU: 1.987s
     CGroup: /system.slice/haproxy.service
             ├─5875 /usr/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid -S /run/haproxy-master.sock
             └─5906 /usr/sbin/haproxy -Ws -f /etc/haproxy/haproxy.cfg -p /run/haproxy.pid -S /run/haproxy-master.sock

Nov 12 11:19:18 cherrypi systemd[1]: Starting haproxy.service - HAProxy Load Balancer...
Nov 12 11:19:21 cherrypi haproxy[5875]: [NOTICE]   (5875) : New worker (5906) forked
Nov 12 11:19:21 cherrypi haproxy[5875]: [NOTICE]   (5875) : Loading success.
Nov 12 11:19:21 cherrypi systemd[1]: Started haproxy.service - HAProxy Load Balancer.
pi@cherrypi:/etc/haproxy $ 
```

13. Reboot the Pi.

Now when you issue HTTP calls to the Pi, they’ll goto the PVS5x.

***

## Setup PiSugar 3 UPS

From [PiSugar 3 Series](https://github.com/PiSugar/PiSugar/wiki/PiSugar-3-Series).

### Software installation

[PiSugar Power Manager Software](https://github.com/PiSugar/PiSugar/wiki/PiSugar-Power-Manager-(Software))

Run the following on the RPi:

```
wget https://cdn.pisugar.com/release/pisugar-power-manager.sh
bash pisugar-power-manager.sh -c release
```

After the installation is finished, manage the battery by visiting `http://my_pi.local:8421` in your browser. (e.g. `http://cherrypi.local:8421`

### Settings

I turned charging projection on:

>PiSugar 3 provides hardware charging protection function.
>
>When this function is turned on, the fully charged power is approximately equivalent to 80% of the battery power, and the voltage will be limited to about 3.8V. Enabling this function will greatly extend the cycle life of the battery by about 8 times (calculated as the battery cycle life doubles for every 0.1V drop in the charge cut-off voltage). It is recommended to turn it on under long-term charging conditions.

### Commands of controlling pisugar-server systemd service

From [PiSugar Docs](https://github.com/PiSugar/PiSugar/wiki/PiSugar-Power-Manager-(Software)#commands-of-controlling-pisugar-server-systemd-service)

```
# reload daemon
sudo systemctl daemon-reload

# check status
sudo systemctl status pisugar-server

# start service
sudo systemctl start pisugar-server

# stop service
sudo systemctl stop pisugar-server

# disable service
sudo systemctl disable pisugar-server

# enable service
sudo systemctl enable pisugar-server
```

### Commands

Example:

```
echo "get battery" | nc -q 0 127.0.0.1 8423
```



**Command** | **Description** | **Response/Usage**
-- | -- | --
get battery | battery level % | battery: [number]
get battery_i | BAT current in A (PiSugar 2 only) | battery_i: [number]
get battery_v | BAT votage in V | battery_v: [number]
get battery_charging | charging status (for new model please use battery_power_plugged and battery_allow_charging to get charging status) | battery_charging: [true\|false]
get model | pisugar model | model: PiSugar 2
get battery_led_amount | charging led amount (2 is for new model) | battery_led_amount: [2\|4]
get battery_power_plugged | charging usb plugged (new model only) | battery_power_plugged: [true\|false]
get battery_charging_range | charging range restart_point% stop_point% (new model only) | battery_charging_range: [number, number]
get battery_allow_charging | whether charging is allowed when usb is plugged (new model only) | battery_allow_charging: [true\|false]
get rtc_time | rtc clock | rtc_time: [ISO8601 time string]
get rtc_alarm_enabled | rtc wakeup alarm enable | rtc_alarm_enabled: [true\|false]
get rtc_alarm_time | rtc wakeup alarm time | rtc_alarm_time: [ISO8601 time string]
get alarm_repeat | rtc wakeup alarm repeat in weekdays (127=1111111) | alarm_repeat: [number]
get button_enable | custom button enable status | button_enable: [single\|double\|long] [true\|false]
get button_shell | shell script when button is clicked | button_shell: [single\|double\|long] [shell]
get safe_shutdown_level | auto shutdown level | safe_shutdown_level: [number]
get safe_shutdown_delay | auto shutdown delay | safe_shutdown_delay: [number]
rtc_pi2rtc | sync time pi => rtc |  
rtc_rtc2pi | sync time rtc => pi |  
rtc_web | sync time web => rtc & pi |  
rtc_alarm_set | set rtc wakeup alarm | rtc_alarm_set [ISO8601 time string] [repeat]
rtc_alarm_disable | disable rtc wakeup alarm |  
set_button_enable | auto shutdown level % | set_button_enable [single\|double\|long] [0\|1]
set_button_shell | auto shutdown level | safe_shutdown_level [single\|double\|long] [shell]
set_safe_shutdown_level | set auto shutdown level % | safe_shutdown_level [number]
set_safe_shutdown_delay | set auto shutdown delay in second | safe_shutdown_delay [number]
set_battery_charging_range | set charging range | set_battery_charging_range [number, number]


