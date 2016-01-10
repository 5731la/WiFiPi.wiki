Here you will find how to setup your RPI (raspberry pi) to be a wifi router!
First make sure your RPI is connected with a ethernet cable (type ping 8.8.8.8 in the pi if you arent sure if you did it right)
ssh into the pi (can't help you there!)


Type the following code:
     
     `sudo apt-get update

     sudo apt-get install isc-dhcp-server

     wget http://adafruit-download.s3.amazonaws.com/adafruit_hostapd_14128.zip

     unzip adafruit_hostapd_14128.zip

     sudo mv hostapd /usr/sbin

     sudo chmod 755 /usr/sbin/hostapd

That will give you the update needed to run the whole thing.
Now we need to get DHCP going, DHCP simply what gives out ip addresses, without DHCP you won't be able to connect!

Type `sudo nano /etc/dhcp/dhcpd.conf`(anywhere that it says nano you can replace with `vi` for pro users) and delete all of the file (if using nano go to top line and hold ctrl-k) and replace with [my code](https://github.com/gidoBOSSftw5731/WiFiPi/blob/master/etc/dhcp/dhcpd.conf) (My version modifies it to the extent that it wouldn't really help doing it manually.) Then do Ctrl-o enter/return Ctrl-x (:wq for vi.)

Then do `sudo nano /etc/default/isc-dhcp-server` and do ctrl-k to remove it all, then paste in [my replacement](https://github.com/gidoBOSSftw5731/WiFiPi/blob/master/etc/default/isc-dhcp-server). save and exit (Ctrl-o enter/return Ctrl-x (:wq for vi.))

Now we are going to start the Wlan0 stuff. Run `sudo ifdown wlan0`. Then type `sudo nano /etc/network/interfaces` and replace it all with [my code](https://github.com/gidoBOSSftw5731/WiFiPi/blob/master/etc/network/interfaces)! Save and exit

Assign a static ip using `sudo ifconfig wlan0 100.64.100.1`.

Now... here comes the fun part! Do `sudo nano /etc/hostapd/hostapd.conf` and... paste in [my code](https://github.com/gidoBOSSftw5731/WiFiPi/blob/master/etc/hostapd/hostapd.conf)! my code will assign a wifi ssid of "WTF WiFi" (change if you must) and password of "wtf bruh" (change if you must) running WPA-PSK (for older device compatibility it runs WPA not WPA2.)

Now... speaking of hostapd, open this file using `sudo nano /etc/default/hostapd` and... replace it with [my code :)](https://github.com/gidoBOSSftw5731/WiFiPi/blob/master/etc/default/hostapd)

Now we can finally stop pasting stuff in and... get to NAT. NAT allows all data to be instead of being tunneled through completely different tunnels, it all goes to 1 tunnel. do `sudo nano /etc/sysctl.conf` and add `net.ipv4.ip_forward=1` to the end (see, you didn't have to copy mine!) then run the following commands.
     
     sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"

     sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

     sudo iptables -A FORWARD -i eth0 -o wlan0 -m state --state RELATED,ESTABLISHED -j ACCEPT

     sudo iptables -A FORWARD -i wlan0 -o eth0 -j ACCEPT

Now run `sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"` and add up iptables-restore < /etc/iptables.ipv4.nat to the end of /etc/network/interfaces (`sudo nano /etc/network/interfaces`)


Now, lets test the AP to make sure we haven't failed yet. run ` sudo /usr/sbin/hostapd /etc/hostapd/hostapd.conf` and you can see if you see WTF WiFi in your available wifi list. If you do the do ctrl-z because we arent done yet!

Now we have to make it a daemon! Daemons run on boot, so let's say power goes out you don't need to ssh back in and turn it on. Type 

  `sudo update-rc.d hostapd enable 
  
  sudo update-rc.d isc-dhcp-server enable`

Lastly run `sudo mv /usr/share/dbus-1/system-services/fi.epitest.hostap.WPASupplicant.service ~/`

Then there! It works, reboot and it (should) come up!