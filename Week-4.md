How to [enable pings](https://www.interserver.net/tips/kb/enable-and-disable-icmp-ping-in-windows-10-firewall/) on windows 10: `netsh advFirewall Firewall add rule name="OSRadar Rule PING IPv4" protocol=icmpv4:8,any dir=in action=allow`
* Make sure to reset firewalls and corresponding boxes after major changes when you are looking to ping things.
* Make sure to set the protocol before port or else it will not work
* If you get the zone/zone policy command is invalid ask for new FW AND MGMT-FW
* Triple check that when you copy commands that they are 100% correct
* [This](https://github.com/Duncanqwe/SEC-350/wiki/Week-4-Firewall-Rules-Update) is your master link for all things firewall setup for exam