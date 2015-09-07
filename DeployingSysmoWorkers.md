Deploying Sysmo Workers
=======================
"Sysmo worker" is a service running on another machine than the main Sysmo-core server to offer resources to execute NChecks actions.

Workers regularly try to connect to the main server, and if they succeed declare themself has a possible resource to execute NChecks modules.

The Sysmo-core then balance the load between all known workers and his own NChecks resource.

## Building Worker
Sysmo-Worker code is included in Sysmo-core source tree. If you have already build Sysmo-core, you just have to run:
```sh
$ rake release_worker
```
and jump to the deploy section.

### Dependencies
To build workers from sources, you will:
* Java JDK version 7 minimum
* A Go compiler
* Ruby Rake

### Building
Install dependencies (tested on Ubuntu 14.04.3 LTS):
```sh
$ sudo apt-get install git openjdk-7-jdk golang ruby ruby-builder
```
 
Run the following commands:
```sh
$ git clone https://github.com/sysmo-nms/sysmo-core.git
$ cd sysmo-core
$ rake release_worker
...
```

Your worker is now built at ./sysmo-worker. You can now create an archive to deploy on other machines:
```sh
$ tar czvf sysmo-worker.tar.gz sysmo-worker
```

### Deploying

Java JRE =< 7 must be present on the target machine.

By default, workers expect to be in the /srv directory, so we are going to follow this convention for simplicity. You can change this behaviour by editing the %INSTALL_LOCATION/sysmo-jworker.properties file.

Once your sysmo-worker.tar.gz is located on the target machine, run the following:
```sh
$ sudo tar xzvf sysmo-worker.tar.gz -C /srv
```
Setuid for pping
```sh
$ sudo chown root:root /srv/sysmo-worker/utils/pping
$ sudo chmod 4755 /srv/sysmo-worker/utils/pping
```

### Configuration

At least, a worker must know where the main sysmo-core server is located. At best, take a look at the [[SysmoSecurityConsiderations]] section.

Edit /srv/sysmo-worker/sysmo-jworker.properties and modify the "master_node" property. Example if your sysmo-core server IP address is 192.168.0.1:
```
...
master_node=sysmo-erlang@192.168.0.1
master_cookie=sysmo-cookie
...
```
Note that the cookie must match the cookie of the sysmo-core (see [[SysmoSecurityConsiderations]]).

### Launch
To start a worker:
```sh
$ /srv/sysmo-worker/bin/sysmo-jworker /srv/sysmo-worker/sysmo-jworker.properties
```
