Installing Sysmo-core server
============================

Installation from sources
-------------------------
The following procedure should work on Windows OS to.
### Dependecies
To build from sources, you will need the following dependencies:
* Java JDK version 8
* A complete Erlang installation
* A Go compiler
* Ruby Rake

Sysmo is actually developed with Oracle-JDK-8, Erlang 17.6 and Go 1.4.2. Other setup should work but are not tested.

### Building
When the required dependencies are installed, the build procedure is prety straightforward...
```sh
$ git clone https://github.com/ssbx/sysmo-core.git
$ cd sysmo-core
$ rake rel
```
... and this is it! A new fresh release is created in the ./sysmo directory. You can use the executable to test it from here:
```sh
$ ./sysmo/bin/sysmo usage
Usage: sysmo {start|start_boot <file>|foreground|stop|restart|reboot|ping|console|getpid|console_clean|console_boot <file>|attach|eval|remote_console|upgrade}
$ ./sysmo/bin/sysmo console
```


### Deploying
There is no "install" target, so move the entire directory to your install location ("/opt" or "/srv" for example). Here are the runtime dependencies:
* Java RE 8
* Apache 2.x

#### Configuring Apache ####
Apache configuration template is located in [./files/http_configs](https://github.com/ssbx/sysmo-core/tree/master/files/http_configs).

#### Startup Scripts ####
There are some template scripts for CentOS and Debian system under [./files/init_scripts](https://github.com/ssbx/sysmo-core/tree/master/files/init_scripts).