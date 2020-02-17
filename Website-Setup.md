## Oh, well, hello there!
It's nice to see you decided to stick around. Here's where we'll be setting up the website our team uses. First, I recommend you clone this repository in your `/etc/` folder; it'll make sense later. Then, we need to install the latest Node.js version using NVM (Node Version Manager):
```bash
sudo git clone https://github.com/creationix/nvm.git /opt/nvm
sudo mkdir /usr/local/nvm
sudo mkdir /usr/local/node
```
Create the file `/etc/profile.d/nvm.sh` as root and paste the following contents:
```bash
export NVM_DIR=/usr/local/nvm
source /opt/nvm/nvm.sh

export NPM_CONFIG_PREFIX=/usr/local/node
export PATH="/usr/local/node/bin:$PATH"
```
Now install the most stable version of Node.js and configure NVM to use it:
```bash
nvm install --lts
nvm alias default 'lts/*'
```
Don't worry if it looks weird, I don't get it either, all it does is just install the most stable version and configure the version manager to use that version.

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

But wait! There's more! Similar to setting up the PAN Server, it'd be nice to make a couple scripts that can run this stuff on boot. This is why we did that weird download of Node.js and also put everything in the `/etc/` folder.

First, let's make a 