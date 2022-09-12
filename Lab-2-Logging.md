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