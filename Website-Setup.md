## Oh, well, hello there!
It's nice to see you decided to stick around. Here's where we'll be setting up the website our team uses. First, I recommend you clone this repository in your `/usr/src/` folder; it'll make sense later. Then, we need to install the latest Node.js version using NVM (Node Version Manager):
```bash
git clone https://github.com/creationix/nvm.git ~/.nvm
sudo echo "source ~/.nvm/nvm.sh" >> ~/.bashrc && sudo echo "source ~/.nvm/nvm.sh" >> ~/.profile
nvm install --lts
```
Now we need to enable root access to our Node.js executable:
```bash
n=$(which node); \
n=${n%/bin/node}; \
chmod -R 755 $n/bin/*; \
sudo cp -r $n/{bin,lib,share} /usr/local
```
Don't worry if it looks weird, I don't get it either, all it does is configure it so node can be run from root and any user.

At this point, we can run the server, but we need to set up the database to store all of the data before we can really get things moving. Let's do that now:

First, let's install one last package:
```bash
sudo apt install mariadb-server
```
And follow the setup process after running this command:
```bash
sudo mysql_secure_installation
```
Once we've got that set up, let's login to our MySQL session and make our database:
```bash
sudo mysql -u root -p
```
Paste the following commands in one at a time, replacing `<team>` and `<password>` with your team number and password of your choice:
```sql
CREATE DATABASE SCOUTING_DATA;
CREATE USER '<team>'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON SCOUTING_DATA.* TO '<team>'@'%';
FLUSH PRIVILEGES;
```
Congraties! You did it! You can now log out of the MySQL session, start up the express server, and connect to it via the IP of the Pi on any connected device.

But wait! There's more! Similar to setting up the PAN Server, it'd be nice to make a couple scripts that can run this stuff on boot. This is why we did that weird download of Node.js and also put everything in the `/usr/src/` folder.

First, let's make another service file at `/etc/systemd/system/node-server.service` and paste the following contents:
```
[Unit]
Description=Node Scouting Server
After=bt-agent.service
Requires=bt-agent.service

[Service]
ExecStart=/usr/local/bin/node /usr/src/scouting-bt-server/server.js

[Install]
WantedBy=multi-user.target
```
Then we'll enable it and reboot to see it in action:
```
sudo systemctl enable node-server.service
sudo reboot
```
Tada! You're done! You can now connect any device to the server and start collecting data. As data is collected, you can access the MySQL database via the PAN server, as well, and use your favorite data viewing software to analyze it. I've included in this repository the Excel file we use.