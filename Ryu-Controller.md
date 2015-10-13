Ryu is written in Python and support the latest OpenFlow protocol.

The installation process would be a bit difficult since the internal host cannot access the internet directly.

If the host can access the internet directly, all the require packages are store in Python Package Index.

They can be installed simply using "pip"

In the close environment, all the packages has to be installed manually

In Ubuntu 12.04.4 environment, it would require all of the following packages in order to install and run Ryu Controller successfully.

1. eventlet
2. msgpack-python
3. netaddr
4. oslo.config
5. pbr
6. six
7. stevedore
8. WebOb

all the above packages can be found in "https://pypi.python.org/pypi"

after download the package, and scp to the internal controller host.

use the following command to unzip the package and install it.

    tar zxvf <package_name>
    cd <package_name>
    sudo python setup.py install

____

## Run Ryu Controller

There are some example scripts in the Ryu controller installation file. 

for example, "rest_topology.py", you can find the script location by using 

    locate rest_topology.py

After you locate the scripts location, go to that document and run the following command
    
    sudo ryu-manager rest_topology.py ofctl_rest.py simple_switch_13.py

If Ryu Controller start normally, you should see the following information

qwerty

