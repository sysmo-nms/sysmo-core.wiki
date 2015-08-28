Sysmo Workers
=============
"Sysmo worker" is a service running on another machine than the main Sysmo-core server to offer resources to execute NChecks actions.
It regularly try to connect to the main server, and if it succeed declare himself has a possible resource to execute NChecks modules.
The Sysmo-core then balance the load between all known workers and his own NChecks resource.


long node name and cookie see "sysmo/releases/1.x/vm.args"