### Firewall changes
* No changes to the firewall were necessary to get domain to work
* Just make sure that when you are setting up the domain that your user account is modded before you join the domain
* IF there is more then one zone make sure to make more than one dns zone

### Wazuh/MGMT02
* The biggest issue was copying over the download command by hand
* Tried a lot of different ways to get a web browser to work but nothing seemed to do it
* When I originally typed the command I put a W instead of a w, this resulted in a loop until I created a _Windows_ group as well as a _windows_ group (worked with the logs to figure this out)
* Also added additional information to my Wazuh page about ports and working with logs