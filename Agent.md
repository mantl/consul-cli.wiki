## Consul /agent endpoint

| Subcommand | Synopsis |
| ---------- | -------- |
| [checks](#check) | Get the checks the agent is managing |
| [force-leave](#force-leave) | Force the removal of a node |
| [join](#join) | Trigger the local agent to join a node |
| [maintenance](#maintenance) | Manage node maintenance mode |
| [members](#members) | Get the members as seen by the serf agent |
| [self](#self) | Get agent configuration |
| [services](#services) | Get the services the agent is managing |

## checks

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_checks)

Get the checks that the agent is managing

### Basic Usage

```shell
Usage: consul-cli agent checks [options]
```

### Examples

```shell
$ ./consul-cli agent checks
{
  "service:docker": {
    "Node": "default",
    "CheckID": "service:docker",
    "Name": "Service 'docker' check",
    "Status": "passing",
    "Notes": "",
    "Output": "active\n",
    "ServiceID": "docker",
    "ServiceName": "docker"
  }
}
```

---

## force-leave

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_force_leave)

Force the removal of a node

### Basic Usage

```shell
Usage: consul-cli agent force-leave [options] nodeName
```

### Examples

```shell
$ ./consul-cli agent force-leave mi-control-01
```

---

## join

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_join)

Triggers the agent to join a node

### Basic Usage

```shell
Usage: consul-cli agent join [options] nodeName
```

### Command Line Options

* `--wan`  
  When `true`, attempt to join a WAN pool instead of a LAN pool. Default is `false`

### Examples

```shell
$ ./consul-cli agent join mi-control-01
```

---

## maintenance

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_maintenance)

Manages node maintenance mode

### Basic Usage

```shell
Usage: consul-cli agent maintenance [options]
```

### Command Line Options

* `--enabled`  
  When `true`, enable maintenance mode on the agent. Default is `true`

* `--reason`  
  Optional text explaining the reason for putting the node in maintenance mode

### Examples

```shell
$ ./consul-cli agent maintenance --enable=true --reason="Maintenance Testing"
```

---

## members

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_members)

Get the cluster members as seen by the local Serf agent. 

### Basic Usage

```shell
Usage: consul-cli agent members [options]
```

### Command Line Options

* `--wan` 
  Get the list of WAN pool members instead of LAN pool members

### Examples

```shell
$ ./consul-cli agent members
[
  {
    "Name": "default",
    "Addr": "10.0.2.15",
    "Port": 8301,
    "Tags": {
      "bootstrap": "1",
      "build": "0.5.2:9a9cc934",
      "dc": "vagrant",
      "port": "8300",
      "role": "consul",
      "vsn": "2",
      "vsn_max": "2",
      "vsn_min": "1"
    },
    "Status": 1,
    "ProtocolMin": 1,
    "ProtocolMax": 2,
    "ProtocolCur": 2,
    "DelegateMin": 2,
    "DelegateMax": 4,
    "DelegateCur": 4
  }
]
```

---

## self

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_self)

Get the local node configuration

### Basic Usage

```shell
Usage: consul-cli agent self [options]
```

### Examples

```shell
$ ./consul-cli agent self
{
  "Config": {
    "ACLDatacenter": "vagrant",
    "ACLDefaultPolicy": "allow",
    "ACLDownPolicy": "allow",
    "ACLTTL": 3e+10,
    "ACLTTLRaw": "",
    "Addresses": {
      "DNS": "",
      "HTTP": "",
      "HTTPS": "",
      "RPC": ""
    },
...
  }
}
```

---

## services

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_services)

Get services managed by the agent

### Basic Usage

```shell
Usage: consul-cli agent services [options]
```

### Examples

```shell
$ ./consul-cli agent services
{
    "docker": {
    "ID": "docker",
    "Service": "docker",
    "Tags": null,
    "Port": 0,
    "Address": ""
  }
}
```



