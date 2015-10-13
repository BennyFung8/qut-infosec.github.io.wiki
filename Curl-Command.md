# Introduction

curl is a command line tool for getting or sending files using url syntax.

# Installation

Ubuntu 12.04 does not install "curl" by default. However, it can be installed from apt-get server easily.

    sudo apt-get update
    sudo apt-get install curl

# Command Reference

When OVS connect to Ryu Controller, OVS would have a unique register ID on Ryu controller.

Optain DPIDs

    curl http://<controller_ip>:8080/stats/switches

Get OVS flows stats

    curl http://<controller_ip>:8080/stats/flow/<dpid>

Add flow manually (here is just a simple example)

    curl -X POST -d '{"dpid":"<dpid>", "priority":"32765","actions":[{"type":"OUTPUT","port":1}],"match":{"in_port":2}}' http://127.0.0.1:8080/stats/flowentry/add

Delete all flows

    curl -X DELETE http://<controller_ip>:8080/stats/flowentry/clear/<dpid>