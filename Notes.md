You will mostly be working with existing systems, unmanaged systems, acquisitions and mergers

Use Visualization with documentation and diagrams

You don't realize you need logs till its too late, how would you figure out what happened

Logs create accountability, who did what and when did they do it

Process for generation, transmission, storage, analysis and disposal

Longer retention for better security and accountability

Logging Infrastrcutre: 

* What is the anticipated volume of logs and how will that grow over the years
* What is the impact of this volume to the network
* Where will the logs be stored and how much space will it take up
* Compression
* Copies
* Rotation/Destruction/Decay requirements
* Who will analyze the logs and what tools will they have at their disposal
* Cost, Schedule and Functionality (A 24/7 SOC is expensive)

Log Management:

* Are all sources producing logs and are they making it from source to storage
* Is the rotation scheme work
* Time, is it synchronized
* Do all log sources have an analytic task associated with them
* Log reduction scheme
* Log normalization

Formatting is important for logs

### Take 1 credit ELK class in October

Its a good idea to not keep your log server and web server in the same environment 

Flat Network: 

Pros: All hosts can services can talk to each other, Workstation to Workstation, Server to Server, SSH anywhere

Cons: Attacks can easily move in the network, attacks aren't visible if they don't traverse a network appliance (firewall, router)

How to separate management traffic:

