# Raspberry Pi Zero W
## AIY Voice Kit

The Voice Kit is a very interesting hardware configuration to start playing with the Raspberry Pi, it includes a Raspberry Pi Zero with Wifi connectivity and a bonnet board with input and output audio capabilities (a microphone and an output to connect a speaker).
All the information about this device and the installation steps can be found [here](https://aiyprojects.withgoogle.com/voice/#project-overview)

The Kit comes with a SD card pre-loaded with the Operative System, however, this could be outdated; the best way to go is download the latest version from the official [git repository](https://github.com/google/aiyprojects-raspbian/releases).
The AIY Kit uses [Raspbian](https://www.raspbian.org/), a Debian based OS optimized for Raspberry Pi hardware with the inclusion of some additional Linux drivers to control the GPIO pins and the bonnet board (either Voice or Vision).

The Raspberry Pi Zero is connected through the GPIO pins with the bonnet board, who has, in turn, its own GPIO pins and LEDs, which are connected to the microcontroller on the bonnet board. A description of how the bonnet board and Raspberry Pi Zero are connected be found [here](https://pinout.xyz/pinout/aiy_voice_bonnet).

## Installation
1. Download the latest [OS version](https://github.com/google/aiyprojects-raspbian/releases)
2. Use [balenaEtcher](https://www.balena.io/etcher/) to flash the image into a SD card
3. Configure the Wifi Connection

## Wifi Connection
Taking advantage of the Wifi capabilities of this device, and avoid the use of a monitor, keyboard and mouse; it’s possible to access the device in a headless way once it starts. To do so, first create a couple of files in the newly flashed SD card, at /boot location.
1. Create a file, named [wpa_supplicant.conf](https://www.systutorials.com/docs/linux/man/5-wpa_supplicant.conf/) to allow an get an automatic connection to the Wifi network, with the following content:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=MX>

network={
 ssid=“network_name"
 psk="password"
 key_mgmt=WPA-PSK
}
```

2. Create an empty file called **ssh**. 
Do not add any line in it, the system will detect this file when booting up and enable SSH.

> Additional resources:
> https://phoenixnap.com/kb/enable-ssh-raspberry-pi
> https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf/

Install the SD Card and turn on the AIY Kit. Once it is up and running, use an application to scan your network for connected devices or access your router (if you have the required password) to search for the newly connected device.

There are several Apps used to scan the Wifi networks and discover all connected devices. A free and easy to use is [Fing](https://www.fing.com/) which can be installed in iOS and Android devices.
Search the network and list the newly added device. Then, from a remote machine, try to connect using:
```shell
$ shh pi@<ip_address>
```

Raspbian OS comes by default with the ‘pi’ user and its password is ‘raspberry’. [More information](https://www.shellhacks.com/raspberry-pi-default-password-how-to-change/).

**Note**: Raspberry Pi Zero does [not support Wifi 5](https://www.lifewire.com/wireless-standards-802-11a-802-11b-g-n-and-802-11ac-816553)

## Headless Environment
Since the GUI won’t be necessary on the device, remove it with the following commands
```
$ sudo apt-get --purge remove 'x11-*'
$ sudo apt autoremove
```

Other option could be not removing the GUI but making the default boot as a [text mode only](https://ubuntuhandbook.org/index.php/2020/05/boot-ubuntu-20-04-command-console/). To do this, edit the **grup** file:
``` 
$ sudo nano /etc/default/grub 
```
And change the line 
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash" 
```
To 
```
GRUB_CMDLINE_LINUX_DEFAULT="text" 
```

Then, update Grub
```
$ sudo update-grub 
```

After next reboot, the system will then always boot to text mode. If you once want to use the GUI again, you can easily start lightdm:
```
$ sudo service lightdm start
```
