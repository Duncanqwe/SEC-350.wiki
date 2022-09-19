## rw01
Ubuntu

How to change password: `passwd`

How to add a user? `sudo useradd _name_`

How to mod a user? `usermod -aG sudo _name_`

How to set a hostname? `hostnamectl set-hostname rw01-ethan` Reboot after you are finished setting the hostname

How to configure a network with a wire connection? Take a look at [these](https://help.ubuntu.com/stable/ubuntu-help/net-manual.html.en) steps and it will help set up basic network connections

How to remove a known ssh address: [Remove](https://www.techrepublic.com/article/how-to-remove-or-update-a-single-entry-from-the-ssh-known-hosts-file/)

## fw01
CentOS

When working with VyOS make sure that when you enter `configure` you end each command with `commit`, `save` and once you are done with configure `exit`

To set a host name: `configure` `set system host-name fw01-ethan`

To change the ethernet description: `set interfaces ethernet eth0 description SEC350-WAN`

To remove dhcp from a ethernet connection in VyOS: `configure` `delete interface ethernet eth0 address dhcp` `commit` `save`

To set a ip address in VyOS: `set interface ethernet eth0 address "enter ip here along with netmask*"` *ex. 10.0.17.116/24 `commit` `save`

Change ethernet name in VyOS: `set interfaces ethernet eth0 description SEC350-WAN` `commit` `save`

**Make sure you change the eth each time you change ethernet ports**

Remove a ip address from a ethernet port:

1. `edit interface ethernet "eth you want to access"`

2. `delete address "ip you want to delete/netmask"` `commit` `save`

Setting up the default gateway and DNS server to firewall "sec350-gateway firewall 10.0.17.2"

1. `set protocols static route 0.0.0.0/0 next-hop "your firewall" (ex. 10.0.17.2)`

2. use tab completion `set system name`

3. use tab completion `set system name-server "your firewall" (ex. 10.0.17.2)` `commit` `save`

## web01
CentOS

Set hostname under `nmtui`

Add a user `useradd "name"`

Add a password `passwd "name"`

make user part of sudo group `usermod -aG wheel "username"`

To remove something from nat source rule 10:

`edit nat source rule 10`
`delete "what you want to delete (ex. source address 172.16.50.0/29)"

Make sure to check your DNS and Gateway

Use [this](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7) to set up httpd

Addding ports to a firewall: `sudo firewall-cmd --zone=public --permanent --add-port=5000/tcp.`

## log01

https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-centos-7

check to see if rsyslog is listening appropriately the set ports `sudo netstat -tupan  | grep "port"`

To make the logger listen to something make a file under `nano /etc/rsyslog.d/"filename" (ex. sec350.conf)`

To restart rsyslog `systemctl restart rsyslog`

Test message on rsyslog `logger -t test "message"`

To look at the messages `sudo tail /etc/rsyslog/messages`