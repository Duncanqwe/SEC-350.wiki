## Ubuntu
* To show date `date`
* `logger -t test whattimeisit`
* `sudo cat /var/log/syslog | grep whatimeisit`
*  Comment out ActionFileDefaultTemplate RSYSLOG... in the rsyslog.conf file
>* `sudo nano /etc/rsyslog.conf`
* `sudo systemctl restart rsyslog`
* `logger -t test whattimeisit2`
* `sudo cat /var/log/syslog | grep whatimeisit2`
* This should show compressed text


## Centos
* To show date `date`
* `logger -t test whattimeisit`
* `sudo tail /var/log/messages | grep whatimeisit`
*  Comment out ActionFileDefaultTemplate RSYSLOG... in the rsyslog.conf file
>* `sudo nano /etc/rsyslog.conf`
* `sudo systemctl restart rsyslog`
* `logger -t test whattimeisit2`
* `sudo tail /var/log/messages | grep whatimeisit2`
* This should show compressed text