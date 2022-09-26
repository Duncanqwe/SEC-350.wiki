# FW1
## DMZ-to-LAN
* set firewall name DMZ-to-LAN default-action 'drop'
* set firewall name DMZ-to-LAN enable-default-log
* set firewall name DMZ-to-LAN rule 1 action 'accept'
* set firewall name DMZ-to-LAN rule 1 state established 'enable'
* set firewall name DMZ-to-LAN rule 10 action 'accept'
* set firewall name DMZ-to-LAN rule 10 description 'SYSLOG to log01'
* set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
* set firewall name DMZ-to-LAN rule 10 destination port '514'
* set firewall name DMZ-to-LAN rule 10 protocol 'udp'
* set firewall name DMZ-to-LAN rule 15 action 'accept'
* set firewall name DMZ-to-LAN rule 15 description 'wazuh agent to log01'
* set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.10'
* set firewall name DMZ-to-LAN rule 15 destination port '1514'
* set firewall name DMZ-to-LAN rule 15 protocol 'tcp'

***

## DMZ-to-WAN
* set firewall name DMZ-to-WAN default-action 'drop'
* set firewall name DMZ-to-WAN enable-default-log
* set firewall name DMZ-to-WAN rule 1 action 'accept'
* set firewall name DMZ-to-WAN rule 1 state established 'enable'

***

## LAN-to-DMZ
* set firewall name LAN-to-DMZ default-action 'drop'
* set firewall name LAN-to-DMZ enable-default-log
* set firewall name LAN-to-DMZ rule 1 action 'accept'
* set firewall name LAN-to-DMZ rule 1 state established 'enable'
* set firewall name LAN-to-DMZ rule 10 action 'accept'
* set firewall name LAN-to-DMZ rule 10 description 'http from LAN to web01'
* set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.3'
* set firewall name LAN-to-DMZ rule 10 destination port '80'
* set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
* set firewall name LAN-to-DMZ rule 20 action 'accept'
* set firewall name LAN-to-DMZ rule 20 description 'ssh from mgmt01->web01'
* set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.3'
* set firewall name LAN-to-DMZ rule 20 destination port '22'
* set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
* set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'

***

## LAN-to-WAN
* set firewall name LAN-to-WAN default-action 'drop'
* set firewall name LAN-to-WAN enable-default-log
* set firewall name LAN-to-WAN rule 1 action 'accept'

***

## WAN-to-DMZ
* set firewall name WAN-to-DMZ default-action 'drop'
* set firewall name WAN-to-DMZ enable-default-log
* set firewall name WAN-to-DMZ rule 10 action 'accept'
* set firewall name WAN-to-DMZ rule 10 description 'HTTP from WAN to web01 on DMZ'
* set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
* set firewall name WAN-to-DMZ rule 10 destination port '80'
* set firewall name WAN-to-DMZ rule 10 protocol 'tcp'

***

## WAN-to-LAN
* set firewall name WAN-to-LAN default-action 'drop'
* set firewall name WAN-to-LAN enable-default-log
* set firewall name WAN-to-LAN rule 1 action 'accept'
* set firewall name WAN-to-LAN rule 1 state established 'enable'

***

## Interfaces
* set interfaces ethernet eth0 address '10.0.17.113/24'
* set interfaces ethernet eth0 description 'SEC350-WAN'

* set interfaces ethernet eth1 address '172.16.50.2/29'
* set interfaces ethernet eth1 description 'ETHAN-DMZ'

* set interfaces ethernet eth2 address '172.16.150.2/24'
* set interfaces ethernet eth2 description 'ETHAN-LAN'

***

## NAT
* set nat source rule 10 description 'NAT FROM DMZ to WAN'
* set nat source rule 10 outbound-interface 'eth0'
* set nat source rule 10 source address '172.16.50.0/29'
* set nat source rule 10 translation address 'masquerade'

* set nat source rule 15 description 'NAT from LAN to WAN'
* set nat source rule 15 outbound-interface 'eth0'
* set nat source rule 15 source address '172.16.150.0/24'
* set nat source rule 15 translation address 'masquerade'

* set nat source rule 20 description 'NAT from MGMT to WAN'
* set nat source rule 20 outbound-interface 'eth0'
* set nat source rule 20 source address '172.16.200.0/28'
* set nat source rule 20 translation address 'masquerade'

***

## Rip and Default Route
* set protocols rip interface eth2
* set protocols rip network '172.16.50.0/29'
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

***

## DNS Forwarding
* set service dns forwarding allow-from '172.16.50.0/29'
* set service dns forwarding allow-from '172.16.150.0/24'

* set service dns forwarding listen-address '172.16.50.2'
* set service dns forwarding listen-address '172.16.150.2'

* set service dns forwarding system

***

## SSH, Hostname and System Name Server
* set service ssh listen-address '0.0.0.0'
* set system host-name 'fw1-ethan'
* set system name-server '10.0.17.2'

***

## SYSLOG
* set system syslog host 172.16.200.10 facility authpriv level 'info'

***

## Zones
* set zone-policy zone WAN interface eth0
* set zone-policy zone DMZ interface eth1
* set zone-policy zone LAN interface eth2

***

### DMZ
* set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
* set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
* set zone-policy zone DMZ interface 'eth1'

***

* ### LAN
* set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
* set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
* set zone-policy zone LAN interface 'eth2'

***

### WAN
* set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
* set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
* set zone-policy zone WAN interface 'eth0'

# FW-MGMT
## LAN-to-MGMT
* set firewall name LAN-to-MGMT default-action 'drop'
* set firewall name LAN-to-MGMT enable-default-log
* set firewall name LAN-to-MGMT rule 1 action 'accept'
* set firewall name LAN-to-MGMT rule 1 state established 'enable'
* set firewall name LAN-to-MGMT rule 10 action 'accept'
* set firewall name LAN-to-MGMT rule 10 description 'SYSLOG to log01'
* set firewall name LAN-to-MGMT rule 10 destination address '172.16.200.10'
* set firewall name LAN-to-MGMT rule 10 destination port '514'
* set firewall name LAN-to-MGMT rule 10 protocol 'udp'
* set firewall name LAN-to-MGMT rule 20 action 'accept'
* set firewall name LAN-to-MGMT rule 20 description 'wazuh-agent to log01'
* set firewall name LAN-to-MGMT rule 20 destination address '172.16.200.10'
* set firewall name LAN-to-MGMT rule 20 destination port '1514'
* set firewall name LAN-to-MGMT rule 20 protocol 'tcp'
* set firewall name LAN-to-MGMT rule 30 action 'accept'
* set firewall name LAN-to-MGMT rule 30 description 'https to log01 from mgmt01'
* set firewall name LAN-to-MGMT rule 30 destination address '172.16.200.10'
* set firewall name LAN-to-MGMT rule 30 destination port '443'
* set firewall name LAN-to-MGMT rule 30 protocol 'tcp'
* set firewall name LAN-to-MGMT rule 40 action 'accept'
* set firewall name LAN-to-MGMT rule 40 description 'ping log01 from mgmt01'
* set firewall name LAN-to-MGMT rule 40 destination address '172.16.200.10'
* set firewall name LAN-to-MGMT rule 40 protocol 'icmp'

***

## MGMT-to-LAN
* set firewall name MGMT-to-LAN default-action 'drop'
* set firewall name MGMT-to-LAN enable-default-log
* set firewall name MGMT-to-LAN rule 1 action 'accept'

***

## Interfaces
* set interfaces ethernet eth0 address '172.16.150.3/24'
* set interfaces ethernet eth0 description 'ETHAN-LAN'
* set interfaces ethernet eth1 address '172.16.200.2/28'
* set interfaces ethernet eth1 description 'ETHAN-MGMT'

***

## Rip and Default Route
* set protocols rip interface eth0
* set protocols rip network '172.16.200.0/28'
* set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

***

## DNS Forwarding
* set service dns forwarding allow-from '172.16.200.0/28'
* set service dns forwarding listen-address '172.16.200.2'
* set service dns forwarding system

***

## SSH, Hostname and System Name Server
* set service ssh listen-address '0.0.0.0'
* set system host-name 'fw-mgmt-ethan'
* set system name-server '172.16.150.2'

***

* ## Zones
* set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'