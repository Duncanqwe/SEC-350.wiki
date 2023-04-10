### Logs
* Windows
> * 64 Bit: `C:\Program Files (x86)\ossec-agent\ossec.log`
> * 32 Bit: `C:\Program Files\ossec-agent\ossec.logs`
* Linux
> * `/var/ossec/logs/ossec.log`
* Mac
> * `/Library/Ossec/logs/ossec.log`

### Ports
* 1514/TCP
> * agent communication
* 1515/TCP
> * enrollment via agent configuration.
* 55000/TCP
> * enrollment via manager API


### Installation
* curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
### Basic setup
* Groups tab in management
* Basic Wazuh agent for Centos07
1. Redhat/CentoS
2. CentOS 6 or higher (Note, it will work on rocky 8)
3. x86_64
4. 172.16.200.10
5. linux
6. Run this command on your web01 server
7. Start the Wazuh agent on web01

* Start an agent and check status
> * `systemctl daemon-reload`
> * `systemctl enable wazuh-agent`
> * `systemctl start wazuh-agent`
> * `systemctl status wazuh-agent`

### Windows
* When setting up a windows Wazuh server make sure to user `net start WazuhSvc` rather then `NET START WazuhSvc` since when its in caps it errors out

## Lost Wazuh Password
* `tar -xvf wazuh-install-files.tar`
* `cat wazuh-install-files/wazuh-password.txt`

