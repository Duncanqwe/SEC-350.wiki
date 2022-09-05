### configure DMZ to WAN
* `set nat source rule 10 description "NAT FROM DMZ to WAN"`
* `set nat source rule 10 outbound-interface eth0`
* `set nat source rule 10 source address 172.16.50.0/29`
* `set nat source rule 10 translation address masquerade`
* `commit`
* `save`

### configure DNS forwarding
* `set service dns farwarding listen-address 172.16.50.2`
* `set service dns farwarding allow-from 172.16.50.0/29`
* `set service dns farwarding system`
* `commit`
* `save`