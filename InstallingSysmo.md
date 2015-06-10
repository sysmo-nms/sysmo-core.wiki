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
git clone https://github.com/ssbx/sysmo-core.git
cd sysmo-core
rake rel
```
... and this is it!