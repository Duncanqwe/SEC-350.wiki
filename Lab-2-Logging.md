## mgmt01
* mgmt01 should be placed on your LAN

## log01
* Custom rsyslog
`module(load="imudp")
input(type="imudp" port="514" ruleset="RemoteDevice")
template(name="DynFile" type="string"
	string="/var/log/remote-syslog/%HOSTNAME%/%$YEAR%.%$MONTH%.%$DAY%.%PROGRAMNAME%.log"
)
ruleset(name="RemoteDevice"){
	action(type="omfile" dynaFile="DynFile")
}`

* Cat the config file to make sure everything is in correctly in the correct section
* Make sure to restart rsyslog
*ls -lR --Color /var/log/remote-syslog/

## web01
* `nano /etc/rsyslog.d/sec350.conf` `authpriv.* @172.16.50.5`

## fw01
* Add fw01 to rsyslog
* (on fw01) `set system syslog host 172.16.50.5 facility authpriv level info`

## Wazuh Setup
* Install `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`
* Firewall ports that wazuh opens
>* 1515/tcp
>* 1514/tcp
>* 514/tcp
>* 514/udp
>* 55000/tcp
>* 443/tcp

* MAKE SURE TO RELOAD YOUR FIREWALL `sudo firewall-cmd --reload` `sudo firewall-cmd --list-all`

* To start a wazuh agent
>* `sudo systemctl daemon-reload`
>* `sudo systemctl enable wazuh-agent`
>* `sudo systemctl start wazuh-agent`