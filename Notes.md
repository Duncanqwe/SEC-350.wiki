You will mostly be working with existing systems, unmanaged systems, acquisitions and mergers

Use Visualization with documentation and diagrams

You don't realize you need logs till its too late, how would you figure out what happened

Logs create accountability, who did what and when did they do it

Process for generation, transmission, storage, analysis and disposal

Longer retention for better security and accountability

### Logging Infrastructure: 

* What is the anticipated volume of logs and how will that grow over the years
* What is the impact of this volume to the network
* Where will the logs be stored and how much space will it take up
* Compression
* Copies
* Rotation/Destruction/Decay requirements
* Who will analyze the logs and what tools will they have at their disposal
* Cost, Schedule and Functionality (A 24/7 SOC is expensive)

### Log Management:

* Are all sources producing logs and are they making it from source to storage
* Is the rotation scheme work
* Time, is it synchronized
* Do all log sources have an analytic task associated with them
* Log reduction scheme
* Log normalization

Formatting is important for logs

### Take 1 credit ELK class in October

Its a good idea to not keep your log server and web server in the same environment 

### Flat Network: 

Pros: All hosts can services can talk to each other, Workstation to Workstation, Server to Server, SSH anywhere

Cons: Attacks can easily move in the network, attacks aren't visible if they don't traverse a network appliance (firewall, router)

Limit what goes into the management network

allow all traffic from LAN to wan to access internet, but only allow certain inbound traffic to LAN

### Zones:

vyOS and others are firewall vendors have a implemented zone based firewalls

Traffic from zone A - B gets its own FW definition

Traffic from zone B - A also gets its own FW difinition

fw01:

WAN - DMZ

DMZ - WAN

DMZ - LAN

LAN - DMZ

LAN - WAN

WAN - LAN

FW-mgmt:

LAN - MGMT

MGMT - LAN


### DMZ from WAN

Allow tcp/80 from WAN to web01

start your first substantive rule at 10 and increment by 10

rule 1 reserved for either allow all or just established

Allow existing and allowed connections from WAN to return through the firewall

Later we will need to allow things such as NTP and software updates though

vyOS firewall major steps:

Step 1: Create the zones - one per interface: 

`set zone-policy zone WAN interface eth0`

Step 2: Create the firewalls:

One in each directions between each zone: `set firewall name WAN-to-DMZ default action drop`

So, if two interfaces/zone = 2 firewalls

Three interfaces/zones = 6 firewalls

Step 3: Assign the firewalls to the zones:

`set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ

Step 4: Create the rules in the firewalls:

`set firewall name DMZ-to-WAN rule X...`

Start all firewall exercises with a default drop and log and only open up those ports and protocols that are required for operation

### Proxy server

Acts as a middle man for all traffic

It gives you control, SSL inspection, you can inspect all traffic, load balancing, simplifies your fire wall rules

Network based:

1. Forward proxy

2. Reverse proxy

Application base:

1. Anonymizer: TOR, i2P BurpSuit, etc

Load Balance(er|ing): distribute traffic load, round robin, least connections, least bandwidth, connection source | Reverse Proxies can also be a solution

### Security & Logging

Used to filter unwanted traffic:

Domains: uvm.edu

Files: exe, zip, javascript, etc

User: who can browse the internet

Durations: how long

### Transparent Proxy: invisible to the end user, inspects them

