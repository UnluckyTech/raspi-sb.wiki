Guide for installation script

## About

This guide will explain how you can download and use this script to turn a Raspberry Pi into a device that will make your network more secure.
Technically this can be used on any Debian based distribution but for the sake of this guide we will be installing within "Raspberry Pi OS Lite (64-bit)

What you Need
- [Raspberry Pi 4](https://amzn.to/3V1v1a7)
- [Micro SD Card](https://amzn.to/49Ce1vx)
- [SD Card Reader](https://amzn.to/49TZStl)

## Install Raspberry Pi OS Lite (64-bit)

![](https://github.com/UnluckyTech/raspi-sb/blob/main/image/imager.gif)

1. Insert the SD Card into PC with the Reader. 
2. Launch [Imager](https://www.raspberrypi.com/software/)
* Raspberry Pi Device - Raspberry Pi 4
* Operating System - Raspberry Pi OS (other) - Raspberry Pi OS Lite (64-bit)
* Storage - "SD CARD"

![](https://github.com/UnluckyTech/raspi-sb/blob/main/image/os.gif)

3. Select "Edit Settings" and ensure you have all these settings configured below
* GENERAL - "Set hostname", "Set username and password", "Set locale settings"
* SERVICES - "Enable SSH", "Use password authentication"
* OPTIONS - Doesn't matter but you can enable everything on this page.

NOTE: We will ssh into the system once installed so you need to have these settings set to what you prefer. Hostname is used to identify the device on the network and get the "IP Address" needed to access the device. User and Password is required to log into device.

4. Once installed insert SD Card into the pi and power it on. It may take 3-5 minutes for initial start up but once completed you will need to identify the IP Address assigned to the pi. Refer to the Network page to view some ways to find such.

## SSH

5. SSH into the pi with the preferred client. On linux you can enter a command similar to this...
```
ssh pi@10.0.0.28
```
Brief breakdown
ssh - the application being used
pi - the user you defined in the settings
10.0.0.28 - IP address of the pi

## Configure Pi

6. Once signed in you will need to install git. 

```
sudo apt update && sudo apt -y upgrade
sudo apt install -y git
```

## Install Script

7. Then follow the README instructions to install/run the script.
```
git clone https://github.com/UnluckyTech/raspi-sb
cd raspi-sb
chmod +x ./main.sh
./main.sh
```

## Run Script

![](https://github.com/UnluckyTech/raspi-sb/blob/main/image/install.png)

8. You will be asked if you want to start the installation. Select "Yes"

![](https://github.com/UnluckyTech/raspi-sb/blob/main/image/menu.png)

9. A menu will be presented with three options
* Full Installation - Installs the recommended containers with little interaction.
* Custom Installation - You choose what containers you want to install.
* Repair Installation - If one of the containers stop responding you can run this script.

10. That's it! Full Installation is the recommended option due to you never having to interact with any additional settings.

WARNING: Ensure you remain in the terminal window while the script runs. As of now there is a issue when it prompts to restart during
tailscale and ufw installations the ui fails to respond. IF the issue occurs you can exit the script and go into custom installation. Select the containers that were not installed and finish from there

