### WSK1

creating a new admin user and adding them to the group:

Search > Computer Management > Local users and Groups > Users

Changing hostname:

Search > About > rename pc

To make NAT Rules (Change number *10*)

When making NATs make sure the dns points to the ethernet's IP address

1. configure
2. set nat source rule 10 description “NAT FROM DMZ to WAN”
3. set nat source rule 10 outbound-interface eth0
4. set nat source rule 10 source address 172.16.50.0/29 200.0/28
5. set nat source rule 10 translation address masquerade
6. set service dns forwarding listen-address 172.16.50.2 or 200.2
7. set service dns forwarding allow-from 172.16.50.0/29 or 200.0/28
8. commit
9. save

If dns isnt working on a static ip try:

`ipconfig /flushdns`

`ipconfig /registerdns`

## Lost Wazuh Password
* `tar -xvf wazuh-install-files.tar`
* `cat wazuh-install-files/wazuh-password.txt`