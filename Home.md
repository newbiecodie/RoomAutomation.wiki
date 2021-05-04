Welcome to the RoomAutomation wiki!

# Steps for KNXD installation

* `sudo apt-get update` 
* `sudo apt-get install debhelper cdbs automake libtool libusb-1.0-0-dev git-core build-essential libsystemd-dev dh-systemd libev-dev cmake`
* `git clone [https://github.com/knxd/knxd.git](https://github.com/knxd/knxd.git)`
* `cd knxd`
* `git checkout stable`
* `dpkg-buildpackage -b -uc`
* `cd..`
* `sudo dpkg -i knxd_*.deb`

* `sudo nano /etc/knxd.conf`

Adjust the entries:
`KNXD_OPTS = "-u / tmp / eib -u / var / run / knx -b ipt: 192.168.188.XX"`
and
`START_KNXD = YES`
* ` /etc/init.d/knxd status `