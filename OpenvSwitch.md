# Introduction

OpenvSwitch is an opensources SDN virtual switches.
It can be installed from Ubuntu apt-get server but it is out-of date and would have bugs. 
It is recommended to install from sources.
However, OpenvSwitch is function at Linux kernel level.
It has to use the openvSwitch version that support the Linux platform Kernel


#Installation 

1. install the following packet from apt-get server

     sudo apt-get install dh-autoreconf libssl-dev openssl

2. download the source code

    wget http://openvswitch.org/releases/openvswitch-2.4.0.tar.gz

3. extract the download file and install

    tar zxvf openvswitch-2.4.0.tar.gz && cd openvswitch-2.4.0
    ./boot.sh
    ./configure --with-linux=/lib/modules/`uname -r`/build
    make -j && sudo make install
    sudo make modules_install
    sudo modprobe gre

4. Confirm OpenvSwitch mount correctly

    lsmod | grep openvswitch

5. set up the ovsdb

    ovsdb-tool create /usr/local/etc/openvswitch/conf.db /usr/local/share/openvswitch/vswitch.ovsschema

6. run either one of the following section

 Option 1: start ovsdb-server (no ssl)

    ovsdb-server --remote=punix:/usr/local/var/run/openvswitch/db.sock --remote=db:Open_vSwitch,Open_vSwitch,manager_options --pidfile --detach --log-file `

 Option 2: start ovsdb-server (with ssl)

    ovsdb-server --remote=punix:/usr/local/var/run/openvswitch/db.sock --remote=db:Open_vSwitch,Open_vSwitch,manager_options --private-key=db:Open_vSwitch,SSL,private_key --certificate=db:Open_vSwitch,SSL,certificate --bootstrap-ca-cert=db:Open_vSwitch,SSL,ca_cert --pidfile --detach --log-file`

7. start ovs-vsctl

    ovs-vsctl --no-wait init

8. start ovs-switchd function

    ovs-vswitchd --pidfile --detach --log-file

9. confirm ovs is running

    ps aux | grep ovs

## Optional Setting for the Installation

It is possible to start OpenvSwitch at the system startup

1. load module when system start up

 `echo "openvswitch " >> /etc/modules`

 `echo "gre" >> /etc/modules`

 `echo "libcrc32c" >> /etc/modules`

2. create a new file `/etc/init.d/openvswitch` and add the following to the file

`#!/bin/sh`

`start-stop-daemon -q -S -x /usr/local/sbin/ovsdb-server -- --remote=punix:/usr/local/var/run/openvswitch/db.sock --remote=db:Open_vSwitch,Open_vSwitch,manager_options --pidfile --detach --log-file`

`sleep 3 # waiting ovsdb-server `

`start-stop-daemon -q -S -x /usr/local/bin/ovs-vsctl -- --no-wait init`

`start-stop-daemon -q -S -x /usr/local/sbin/ovs-vswitchd -- --pidfile --detach --log-file`

and change the permission of this file

 `chmod +x /etc/init.d/openvswitch`

 `update-rc.d -f openvswitch defaults`