### DMZ-to-LAN
set firewall name DMZ-to-LAN default-action 'drop'
set firewall name DMZ-to-LAN enable-default-log
set firewall name DMZ-to-LAN rule 1 action 'accept'
set firewall name DMZ-to-LAN rule 1 state established 'enable'
set firewall name DMZ-to-LAN rule 10 action 'accept'
set firewall name DMZ-to-LAN rule 10 description 'SYSLOG to log01'
set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 10 destination port '514'
set firewall name DMZ-to-LAN rule 10 protocol 'udp'
set firewall name DMZ-to-LAN rule 15 action 'accept'
set firewall name DMZ-to-LAN rule 15 description 'wazuh agent to log01'
set firewall name DMZ-to-LAN rule 15 destination address '172.16.200.10'
set firewall name DMZ-to-LAN rule 15 destination port '1514'
set firewall name DMZ-to-LAN rule 15 protocol 'tcp'
## DMZ-to-WAN
## LAN-to-DMZ
## LAN-to-WAN
## WAN-to-DMZ
## WAN-to-LAN
## Interfaces
## NAT
## Rip and Default Route
## DNS Forwarding
## SSH, Hostname and System Name Server
## SYSLOG
## Zones

### fw-mgmt
## LAN-to-MGMT
## MGMT-to-LAN
## Interfaces
## Rip and Default Route
## DNS Forwarding
## SSH, Hostname and System Name Server
## SYSLOG
## Zones