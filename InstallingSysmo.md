Installing Sysmo-core server
============================
To interact with the server, you will also need to download or build the [Sysmo-operator UI](https://github.com/sysmo-nms/sysmo-operator).

### Dependencies
To build from sources, you will need the following dependencies:
* Java JDK version 7 minimum
* A complete Erlang installation
* A Go compiler
* Ruby Rake

Sysmo is actually developed with Openjdk-7, Erlang-17.6 and Go-1.4.2. Other setup should work but are not tested.

### Building
Install dependencies (tested on Ubuntu 14.04.3 LTS):
```sh
$ sudo apt-get install git openjdk-7-jdk erlang golang ruby rake
$ sudo gem install builder
```
 
When the required dependencies are installed run the following commands:
```sh
$ git clone https://github.com/sysmo-nms/sysmo-core.git
$ cd sysmo-core
$ rake release
...
```
A new fresh release is created in the ./sysmo directory. You can use the executable to test it from here:
```sh
$ ./sysmo/bin/sysmo usage
Usage: sysmo {start|start_boot <file>|foreground|stop|restart|reboot|ping|console|getpid|console_clean|console_boot <file>|attach|eval|remote_console|upgrade}
$ ./sysmo/bin/sysmo console
```
Type "q()." to quit the console.

### Deploying

Read and understand the [[SysmoSecurityConsiderations]] for correctly configuring sysmo.

##### Runtime dependencies
Once built, the only runtime dependency is a Java-JRE >= 7.

##### Set UID #####
The portable ping executable must have root privileges if Sysmo-core is executed from a non root user.

```sh
$ sudo chown root:root ./sysmo/utils/pping
$ sudo chmod 4755 ./sysmo/utils/pping
```

##### Install #####
There is no "install" target, so move the entire directory to your install location ("/opt" or "/srv" for example).
```sh
$ sudo mv ./sysmo/ /srv/
```

##### Init scripts #####
There are some template scripts for CentOS and Debian system under [./files/init_scripts](https://github.com/sysmo-nms/sysmo-core/tree/master/files/init_scripts).

### What's next
If you plan to have a huge number of elements to monitor, you can see the documentation for installing aditionnal workers at [[DeployingSysmoWorkers]].