Now that you've been given fair warning, let's get this set up.
First, we'll need a couple packages:
```
sudo apt-get install bridge-utils bluez python-dbus python-gobject
```
Then, we'll need to install a couple scripts.
```
cd /usr/local/bin/
sudo wget https://raw.githubusercontent.com/opustecnica/public/master/raspberrypi/PAN/blueagent5.py
sudo wget https://raw.githubusercontent.com/mk-fg/fgtk/master/bt-pan
```
Rename the executable script to a real python file type.
```
sudo mv ./bt-pan ./bt-pan.py
```
Change the permissions of the files to make them executable.
```
sudo chmod 755 /usr/local/bin/blueagent5.py
sudo chmod 755 /usr/local/bin/bt-pan.py
```
Next, we'll edit the `/etc/network/interfaces` file and paste the following at the bottom (or anywhere, doesn't matter).
```
...
auto pan0
iface pan0 inet manual
	bridge_stp off
	bridge_ports eth0
```
Now we need to edit the `etc/dhcpcd.conf` file to set our custom IP for the server. Insert the following towards the top of the file and change the X's to whatever you want. I recommend the first two and last two digits of your team number, so it's easy to memorize:
```
interface eth0
static ip_address=192.168.XX.XX/24
nolink

interface pan0
static ip_address=192.168.XX.XX/24
nolink
```
Then, we'll uncomment or add the following line in the `/etc/bluetooth/main.conf` file, if it doesn't already exist.
```
...
DiscoverableTimeout = 0
```
Reboot to see the changes take effect. You should now see the new PAN adapter under your network devices.
```
ifconfig
```
Configure the Bluetooth adapter to accept new traffic.
```
sudo hciconfig hci0 lm master,accept
```
Initialize the server and agent.
```
sudo bt-pan.py server pan0 &
sudo blueagent5.py -c NoInputNoOutput &
```
At this point, you're done! You can now connect to the Pi via Bluetooth and access any web server you have established on the Pi via the IP we found earlier. However, it might be nice to set up some scripts that run this stuff automatically on boot. Let's do that:

First, let's make the file `/etc/systemd/system/bt-pan.service` and paste the following contents in it:
```
[Unit]
Description=Bluetooth PAN
After=bluetooth.service
Requires=bluetooth.service

[Service]
ExecStart=/usr/local/bin/bt-pan.py server pan0

[Install]
WantedBy=multi-user.target
```
Then, make the file `/etc/systemd/system/bt-agent.service` and paste the following contents in this one:
```
[Unit]
Description=Bluetooth Agent
After=bt-pan.service
Requires=bt-pan.service

[Service]
ExecStart=/usr/local/bin/blueagent5.py -c NoInputNoOutput

[Install]
WantedBy=multi-user.target
```
Now, let's enable these bad boys and reboot to see em in action:
```
sudo systemctl enable bt-pan.service
sudo systemctl enable bt-agent.service
sudo reboot
```
And badda bing badda boom you got yourself a seamless startup process for your PAN service. At this point, you can stop the process here and do your own thing, unless you want to use our scouting setup, in which case you can continue onto the next part, [Website Setup](https://github.com/drwhorx/scouting-bt-server/wiki/Website-Setup)