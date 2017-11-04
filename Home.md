Welcome to the WiFiPi wiki!
WiFiPi is a small software to use a raspberry pi as a wifi hotspot. Please note that this will require a ethernet cable to work properly (you could use 2 wifi dongles but that will be quite confusing and unreliable since linux makes all dongles the same ID.) This GitHub is in version 1.0 and is always being updated, check up on things periodically for extra hugs being added! Ipv6 added in 1.0!

You will need to download isc-dhcp-server and hostapd with the following commands:
`sudo apt-get update`

`sudo apt-get install isc-dhcp-server`

`wget http://adafruit-download.s3.amazonaws.com/adafruit_hostapd_14128.zip`

`unzip adafruit_hostapd_14128.zip`

`sudo mv /usr/sbin/hostapd /usr/sbin/hostapd.ORIG`

`sudo mv hostapd /usr/sbin`

`sudo chmod 755 /usr/sbin/hostapd`

Have a nice day and extra hugs to you for looking here!

~~Also note: you must use [Raspbian Wheezy (Not avalible anymore, use Raspbian Jessie)](https://www.raspberrypi.org/downloads/raspbian/) for this to work.~~ N/A, follow https://github.com/gidoBOSSftw5731/WiFiPi/wiki/For-Newer-versions-(Jessie-and-up) now, Thank god for lady ada updating her tutorial!


We are not at all affitiated with WiFiPi.net (yet.)