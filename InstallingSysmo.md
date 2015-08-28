Installing Sysmo-core server
============================
Note: A web UI is planned in the next release. The only UI available now, is our Operator product. You can [download](http://www.sysmo.io/Downloads) it and use it freely with this beta version, but be warned that in the future, you will require a valid license to use it.

### Dependencies
To build from sources, you will need the following dependencies:
* Java JDK version 7 minimum
* A complete Erlang installation
* A Go compiler
* Ruby Rake

Sysmo is actually developed with Openjdk-7, Erlang-17.6 and Go-1.4.2. Other setup should work but are not tested.

### Building
Install dependencies (example on Debian):
```sh
$ sudo apt-get install git openjdk-7-jdk erlang golang ruby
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