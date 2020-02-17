## Disclaimer:
The views expressed in this wiki do not represent those of FRC Team 5530

Please don't sue me
## Greetings!
This is the main page for FRC Team 5530's Bluetooth Scouting Network. If you wish, you can skip right to the [setup](https://github.com/drwhorx/scouting-bt-server/wiki/PAN-Setup) section to get started. This system makes use of the Bluetooth protocol PAN (Personal Area Network) to connect almost any device to a host server (in this case, a Raspberry Pi) and transmit data with as little setup on the spot as possible. The main goals when creating this project were the following:
* Initialize some sort of communication network that can transmit Scouting data between devices.
* Complies with FRC Event Rule E12:
> **No wireless communication.** Teams may not set up their own 802.11a/b/g/n/ac (2.4GHz or 5GHz) wireless communication (e.g. access points or ad-hoc networks) in the venue.
>> A wireless hot spot created by a cellular device, camera, etc. is still considered an access point.
* Requires as little setup on the user's end as possible (this also means no additional software may be installed on the user's device).
* Can be connected to by almost any brand device (Android, Apple, etc.).

The advantage of Bluetooth is that it almost checks off all of these requirements. Bluetooth is fairly universal to smartphones, is in compliance with Rule E12, and requires little setup on the user's end. The fun part is getting it to work. This is my only experience in ever working with PAN and I can certainly say it will be my last. If you can, just use an access point, but at venues, you can't, so this was the only other solution I could come up with.

Here's your obligatory warning: this is an extremely tedious process. I have outlined all of the commands for you to execute in order, but if something goes wrong, expect to spend some time debugging. Getting this set up without any tutorial took about 9 hours. I expect it'll take you 20 minutes best case scenario where there are no errors, and worst case about 2-3 hours.

## Overview
For the purposes of this project, let's think of a PAN as just a fake WiFi network. I know, I know, that's not what it is, but in this case, the network is just a stand-in for WiFi since that's not allowed. The host has an IP address, the connected devices can talk to it like it's a web server, and some devices just straight up display it as WiFi, so if it walks like a duck and quacks like a duck, she's a witch.

In this project, we use a Raspberry Pi model B running Raspbian Jessie. Jessie was the latest version I could get this server to run on and the most recent Pi that can run Jessie is the model B. You're welcome to try this on a later OS and model, but results are not guaranteed and this is a _very_ tedious process, so it's best not to waste your time to only have it fail.

The actual web server we used is a Node.js express server that hosts a main website and an admin console. The main website is what the users see when they're scouting. They'll be presented with multiple fields to fill out while they're watching teams play matches. The console is used to manage mistakes in data like typos, duplicates, etc. Trust me, it happens all the time.

The data is stored in a MariaDB Database on the Pi. This is so you can use any graphical interface you want to access the data. In our case, we used an Excel spreadsheet linked to the data so we could get pretty graphs and cool colors. (Also, it's one less graphical interface I actually have to make)

The cool thing about this project is that it's extremely flexible. Don't like my UI for the scouting app? Ouch, my feelings, but whatever, just make your own website. Don't like messing with HTML and Javascript? That's cool, me neither and I do it anyways, but you don't have to! Once the PAN is set up, you can do whatever you damn please, whether that be a native app, a different kind of website, or some other weird solution, the sky's the limit.