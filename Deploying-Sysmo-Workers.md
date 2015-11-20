Deploying Sysmo Workers
=======================
"Sysmo workers" are services running on other machines than the main Sysmo-core server to offer resources to execute NChecks modules.

Workers regularly try to connect to the main server, and if they succeed declare themself has a possible resource to execute NChecks modules.

The Sysmo-core server balance the load between all known workers and his own NChecks resource.

## Building Worker
Sysmo-Worker code is included in Sysmo-core source tree. If you have already build Sysmo-core, you just have to run:
```sh
$ rake release_worker
```
and jump to the deploy section.

### Dependencies
To build workers from sources, you will need:
* Java JDK version 7 minimum
* A Go compiler >= 1.4
* Ruby Rake

### Building
 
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

Java JRE >= 7 must be present on the target machine.

By default, workers expect to be in the /srv directory. We are going to follow this convention for simplicity. You can change this behaviour by editing the %INSTALL_LOCATION%/sysmo-worker.properties file.

Once your sysmo-worker.tar.gz is located on the target machine, run the following:
```sh
$ sudo tar xzvf sysmo-worker.tar.gz -C /srv
```
Setuid for pping
```sh
$ sudo chown root /srv/sysmo-worker/utils/pping
$ sudo chmod 4755 /srv/sysmo-worker/utils/pping
```

### Configuration
Workers must know where the are the main sysmo-core server and state server.

Edit /srv/sysmo-worker/sysmo-worker.properties and modify the "master_node" property. Example if your sysmo-core server IP address is 192.168.0.1:
```
...
master_node=sysmo-erlang@192.168.0.1
master_cookie=ERLANG-COOKIE-STRING
state_server=192.168.0.1
state_server_port=9760
...
```
* the ERLANG-COOKIE-STRING must match the cookie of the sysmo-core main server (*see $INSTALL_DIR/etc/vm.args*).
* the *state_server_port* must match the one defined on sysmo-core in *$INSTALL_DIR/etc/sysmo.properties*.

### Launch
To start a worker:
```sh
$ /srv/sysmo-worker/bin/sysmo-worker /srv/sysmo-worker/sysmo-worker.properties
```
