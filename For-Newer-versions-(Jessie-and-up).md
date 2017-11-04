This entire section is copied from https://learn.adafruit.com/setting-up-a-raspberry-pi-as-a-wifi-access-point/install-software (The inspiration for this project) in the 'Update hostapd (maybe)' Section, Thanks a ton to them!
> If you are running Raspberry pi kernel 4.4.13-v7+ or greater (check your kernel vesion with uname -a), you do not need to do this step.

> If you are using the Raspberry Pi 3 built-in WiFi or are not using RTL8192-like WiFi adapter, then skip this step!

> Before we can run the access point software, we have to update it to a version that supports the WiFi adapter. 
> First get the new version by typing in 

> wget http://adafruit-download.s3.amazonaws.com/adafruit_hostapd_14128.zip

> to download the new version (check the next section for how to compile your own updated hostapd) then 

> unzip adafruit_hostapd_14128.zip

> to uncompress it. Move the old version out of the way with

> sudo mv /usr/sbin/hostapd /usr/sbin/hostapd.ORIG

> And move the new version back with 

> sudo mv hostapd /usr/sbin

> set it up so its valid to run with

> sudo chown root:root /usr/sbin/hostapd

> sudo chmod 755 /usr/sbin/hostapd