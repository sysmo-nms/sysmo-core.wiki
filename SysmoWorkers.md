Sysmo Workers
=============
"Sysmo worker" is a service running on another machine than the main Sysmo-core server to offer resources to execute NChecks actions.

Workers regularly try to connect to the main server, and if they succeed declare themself has a possible resource to execute NChecks modules.

The Sysmo-core then balance the load between all known workers and his own NChecks resource.

## Building Worker
Sysmo-Worker code is included in Sysmo-core source tree. If you have already build Sysmo-core, you just have to run:
```sh
$ rake release-worker
```
and jump to the deploy section.

### Dependencies
To workers from sources, you will:
* Java JDK version 7 minimum
* A Go compiler
* Ruby Rake

### Building
Install dependencies (example on Debian):
```sh
$ sudo apt-get install git openjdk-7-jdk golang ruby
```
 
Run the following commands:
```sh
$ git clone https://github.com/sysmo-nms/sysmo-core.git
$ cd sysmo-core
$ rake release-worker
...

Your worker config is now built and located in ./sysmo-worker.
long node name and cookie see "sysmo/releases/1.x/vm.args"