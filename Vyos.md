##  configure DMZ to WAN
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`

### configure DNS forwarding
* `set service dns forwarding listen-address 172.16.50.2`
* `set service dns forwarding allow-from 172.16.50.0/29`
* `set service dns forwarding system`
* `commit`
* `save`

## configure LAN to WAN
* `set nat source rule 20 description "NAT FROM DMZ to WAN"`
* `set nat source rule 20 outbound-interface eth0`
* `set nat source rule 20 source address 172.16.150.0/24`
* `set nat source rule 20 translation address masquerade`
* `commit`
* `save`

### configure DNS forwarding
* `set service dns forwarding listen-address 172.16.150.2`
* `set service dns forwarding allow-from 172.16.150.0/24`
* `set service dns forwarding system`
* `commit`
* `save`

## Change your password
* `set system login user [username] authentication plaintext-password [password]`


## Set up Rip on (1) FW and (2) MGMT-FW
1. `set protocols rip interface eth2`
>1. `set protocols rip network 172.16.50.0/29`
2. `set protocols rip interface eth0`
>2. `set protocols rip network '172.16.200.0/28'`

##  configure MGMT to WAN
* `set nat source rule 20 description "NAT FROM MGMT to WAN"`
* `set nat source rule 20 outbound-interface eth0`
* `set nat source rule 20 source address 172.16.200.0/28`
* `set nat source rule 20 translation address masquerade`
* `commit`
* `save`

## Make sure to set up DNS on both firewalls after rip
###FW01
* `set service dns forwarding listen-address 172.16.200.2`
* `set service dns forwarding allow-from 172.16.200.0/28`
* `commit`
* `save`

###MGMT-FW
* `set service dns forwarding listen-address 172.16.200.2`
* `set service dns forwarding allow-from 172.16.200.0/28`
* `set service dns forwarding system`
* `commit`
* `save`

## configure LAN to MGMT
* set nat source rule 40 description "NAT FROM LAN to MGMT"
* set nat source rule 40 outbound-interface eth2
* set nat source rule 40 source address 172.16.200.0/28
* set nat source rule 40 translation address masquerade
