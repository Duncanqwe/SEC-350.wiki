## Ubuntu
* To show date `date`
* `looger -t test whattimeisit`
* `sudo cat /var/log/syslog | grep whatimeisit`
*  Comment out ActionFileDefaultTemplate RSYSLOG... in the rsyslog.conf file
* `sudo systemctl restart rsyslog`
* `looger -t test whattimeisit2`
* `sudo cat /var/log/syslog | grep whatimeisit2`
* This should show compressed text
