## Oh, well, hello there!
It's nice to see you decided to stick around. Here's where we'll be setting up the website our team uses. First, I recommend you clone this repository in your `/usr/src/` folder; it'll make sense later. Next, install Node.js. There are many ways to do it and it's often dependent on what version of raspbian you have, so you're on your own on this one, just make sure the file location in the service file we create later matches the install location for your system. If not, just edit the service file.

At this point, we can run the server, but first we need to set up the database to store all of the data before we can really get things moving. Let's do that now:

First, let's install one last package:
```
sudo apt install mariadb-server
```
And follow the setup process after running this command:
```
sudo mysql_secure_installation
```
Once we've got that set up, let's login to our MySQL session and make our database:
```
sudo mysql -u root -p
```
Paste the following commands in one at a time, replacing `<team>` and `<password>` with your team number and password of your choice, and log out once you're done:
```
CREATE DATABASE SCOUTING_DATA;
CREATE USER '<team>'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON SCOUTING_DATA.* TO '<team>'@'%';
FLUSH PRIVILEGES;
```
Theoretically, we're done at this point, but wait, there's more! Similar to setting up the PAN Server, it'd be nice to make a couple scripts that can run the Node file on boot. This is why we did that weird download of Node.js and also put everything in the `/usr/src/` folder.

First, let's make another service file at `/etc/systemd/system/node-server.service` and paste the following contents, where `<team>` and `<password>` are the fields we entered earlier when we configured the database:
```
[Unit]
Description=Node Scouting Server
After=bt-agent.service
Requires=bt-agent.service

[Service]
ExecStart=/usr/local/bin/node /usr/src/scouting-bt-server/server.js <team> <password>

[Install]
WantedBy=multi-user.target
```
Then we'll enable it and reboot to see it in action:
```
sudo systemctl enable node-server.service
sudo reboot
```
Tada! You're done! You can now connect any device to the server and start collecting data. As data is collected, you can access the MySQL database via the PAN server and use your favorite data viewing software to analyze it. I've included in this repository the Excel file we use.