Set the admin password
----------------------
After install the "admin" password is "password". Edit the *users.xml* file to set a little stronger password for the default admin user.
You will find the file in *$INSTALL_LOCATION/sysmo/etc/* or if you have used one of our repositories in */etc/sysmo-nms/*.

Set the Erlang private Cookie
-----------------------------
Edit the *vm.args* files to define the a strong cookie. Again, the file is located in *INSTALL_LOCATION/sysmo/etc/*.

Then, Start the service
-----------------------
If you have installed the server via one of our repository, run the following:
```sh
$ sudo systemctl enable sysmo
$ sudo systemctl start sysmo
```
else 
```sh
$ $INSTALL_LOCATION/sysmo/bin/sysmo start
```