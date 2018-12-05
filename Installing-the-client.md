This guide covers the installation of the printi client on your Onion Omega2+.
First, follow the [guide on setting up your Omega from the Onion website](https://docs.onion.io/omega2-docs/first-time-setup.html). I assume that you can access you Omega via the command line (either via SSH or over serial).

_Anything inside a code block is are commands that you need to run on your Omega._

In case the Onion is not yet connected to your Wi-Fi network:
```shell
wifisetup add -ssid "your ssid" -encr psk2 -password "your password"
# when running an automated setup:
sleep 30
```

Change the root password using `passwd`.

```
opkg update
opkg install git git-http ca-bundle python3 python3-pip

pip3 install requests
```

To disable forwarding internet over the AP (which has the easy to guess password `12345678`), remove the entire `forward` section from `/etc/config/firewall` using `vim`. Restart the firewall with:
```
/etc/init.d/firewall restart
```

Change the SSID of the AP with
```
uci set wireless.ap.ssid=printi-XXXXXXX
uci commit wireless
/etc/init.d/network restart
```

Remove the built-in `uhttpd` web server that normally serves the Onion Console and web interface.
```
rm /etc/init.d/uhttpd
reboot
```

Download the client:
```
cd ~
git clone --depth=1 https://github.com/fons-/printi
mkdir /etc/printi
cp printi/client/PrintiConfigServer/PrintiConfigServer/config.ini /etc/printi/config.ini
```
If you wish, you can change the printer name be editing `/etc/printi/config.ini`. You can also do this later using the web interface.

Using `df` should now show that the 32MB disk is 83% occupied. (We might be able to improve on this by installing `requests` from source, without pip.) 

Configure your Omega to run the client at boot:

```
vim /etc/rc.local
```
Add the following lines before `exit 0`:
```shell
# To be added to /etc/rc.local:
sleep 1
sh /root/printi/client/updateandrun.sh
```

The printi client should now be set up!
```
reboot
```
