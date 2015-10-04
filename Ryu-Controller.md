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
