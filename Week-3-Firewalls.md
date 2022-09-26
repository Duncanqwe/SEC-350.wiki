# Week 3 FW01 Settings
* set interfaces ethernet eth0 address '10.0.17.113/24'
* set interfaces ethernet eth0 description 'SEC350-WAN'
* set interfaces ethernet eth1 address '172.16.50.2/29'
* set interfaces ethernet eth1 description 'ethan-dmz'
* set interfaces ethernet eth2 address '172.16.150.2/24'
* set interfaces ethernet eth2 description 'ethan-lan'
* set nat source rule 10 description 'NAT FROM DMZ to WAN'
* set nat source rule 10 outbound-interface 'eth0'
* set nat source rule 10 source address '172.16.50.0/29'
* set nat source rule 10 translation address 'masquerade'
* set nat source rule 15 description 'NAT FROM MGMT to WAN'
* set nat source rule 15 outbound-interface 'eth0'
* set nat source rule 15 source address '172.16.200.0/28'
* set nat source rule 15 translation address 'masquerade'
* set nat source rule 30 description 'NAT FROM LAN TO WAN'
* set nat source rule 30 outbound-interface 'eth0'
* set nat source rule 30 source address '172.16.150.0/24'
* set nat source rule 30 translation address 'masquerade'
* set nat source rule 40 description 'NAT FROM LAN to MGMT'
* set nat source rule 40 outbound-interface 'eth2'
* set nat source rule 40 source address '172.16.200.0/28'
* set nat source rule 40 translation address 'masquerade'
* set protocols rip interface eth2
* set protocols rip network '172.16.50.0/29'
* set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
* set service dns forwarding allow-from '172.16.50.0/29'
* set service dns forwarding allow-from '172.16.150.0/24'
* set service dns forwarding allow-from '172.16.200.0/28'
* set service dns forwarding listen-address '172.16.50.2'
* set service dns forwarding listen-address '172.16.150.2'
* set service dns forwarding listen-address '172.16.200.2'
* set service dns forwarding system
* set service ssh listen-address '0.0.0.0'
* set system conntrack modules ftp
* set system conntrack modules h323
* set system conntrack modules nfs
* set system conntrack modules pptp
* set system conntrack modules sip
* set system conntrack modules sqlnet
* set system conntrack modules tftp
* set system host-name 'fw1-ethan'
* set system login user vyos authentication encrypted-password '$cTkV2Mz9NQS475Lx$oDy/OBT4pelrlAXWsYXFKucVkV3NlX5/zCZ17aXDRs8IZ6TOTckqtfsgBTKx1ju8fhsPGmRS76myrH7s4J1kb/'
* set system name-server '10.0.17.2'
* set system ntp server time1.vyos.net
* set system ntp server time2.vyos.net
* set system ntp server time3.vyos.net
* set system syslog host 172.16.200.2 facility authpriv level 'info'

# Week 3 FW-MGMT Settings
* set interfaces ethernet eth0 address '172.16.150.3/24'
* set interfaces ethernet eth0 description 'SEC350-LAN'
* set interfaces ethernet eth1 address '172.16.200.2/28'
* set interfaces ethernet eth1 description 'SEC350-MGMT'
* set protocols rip interface eth0
* set protocols rip network '172.16.200.0/28'
* set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
* set service dns forwarding allow-from '172.16.200.0/28'
* set service dns forwarding listen-address '172.16.200.2'
* set service dns forwarding system
* set service ssh listen-address '0.0.0.0'
* set system conntrack modules ftp
* set system conntrack modules h323
* set system conntrack modules nfs
* set system conntrack modules pptp
* set system conntrack modules sip
* set system conntrack modules sqlnet
* set system conntrack modules tftp
* set system host-name 'fw-mgmt-ethan'
* set system login user vyos authentication encrypted-password '$rtMamVmO1Ef0Xdaj2mHmTwtdbrVQ2QrtH59rfbVljQY8AppPWh0SRlIWpia6OYcNJr2/9XYxJXoe65Or4.eI1Eca17sBJurXZVWI/'
* set system login user vyos authentication plaintext-password ''
* set system name-server '172.16.150.2'
