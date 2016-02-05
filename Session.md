## Consul /session endpoing

| Subcommand | Synopsis |
| ---------- | -------- |
| [create](#create) |      Create a new session |
| [destroy](#destroy) |     Destroy a session |
| [info](#info) |        Get information on a session |
| [list](#list) |        List active sessions for a datacenter |
| [node](#node) |        Get active sessions for a node |
| [renew](#renew) |       Renew the given session |
 
## create

[API Reference](https://consul.io/docs/agent/http/session.html#session_create)

Create new session

### Basic Usage

```shell
Usage: consul-cli session list [options]
```

### Command Line Options

* `--lock-delay=<duration>`  
  The amount of time before another process can acquire the lock after it is released. A duration of zero indicates that the lock can be immediately acquired after release. The default is 15s

* `--name=<sessionName>`  
  Assign the human-readable name to the session

* `--node=<nodeName>`  
  Associate the newly created session with `nodeName`. By default, the agent's name is used

* `--checks=<checkName>`  
  Associate the check with the newly created session. Multiple `--checks` options can be specified on the command line

*  `--behavior=[delete|release]`  
  Lock behavior when the session is invalidated

*  `--ttl=<duration>`  
  Time to Live for the session. A value of zero indicates that the session does not expire. The default is `15s`

### Examples

```shell
$ ./consul-cli session create --ttl=0
d385ba9d-696e-4b98-5962-18bad549247e
```

---

## destroy

[API Reference](https://consul.io/docs/agent/http/session.html#session_destroy)

Destroy the given session

### Basic Usage

```shell
Usage: consul-cli session destroy [options] sessionId
```

### Examples

```shell
$ ./consul-cli session destroy d385ba9d-696e-4b98-5962-18bad549247e
$
```

---

## info

[API Reference](https://consul.io/docs/agent/http/session.html#session_info)

Get information on a session

### Basic Usage

```shell
Usage: consul-cli session info [options] sessionId
```

### Examples

```shell
$ ./consul-cli session info d385ba9d-696e-4b98-5962-18bad549247e
{
  "CreateIndex": 462,
  "ID": "d385ba9d-696e-4b98-5962-18bad549247e",
  "Name": "",
  "Node": "default",
  "Checks": [
    "serfHealth"
  ],
  "LockDelay": 0,
  "Behavior": "release",
  "TTL": "0"
}
```

---

## list

[API Reference](https://consul.io/docs/agent/http/session.html#session_list)

List active sessions for a datacenter

### Basic Usage

```shell
Usage: consul-cli session list [options]
```

### Examples

```shell
$ ./consul-cli session list 
[
  {
    "CreateIndex": 462,
    "ID": "d385ba9d-696e-4b98-5962-18bad549247e",
    "Name": "",
    "Node": "default",
    "Checks": [
      "serfHealth"
    ],
    "LockDelay": 0,
    "Behavior": "release",
    "TTL": "0"
  }
]
```

---

## node

[API Reference](https://consul.io/docs/agent/http/session.html#session_node)

Get the active sessions for a node

### Basic Usage

```shell
Usage: consul-cli session node [options] nodeName
```

### Examples

```shell
$ ./consul-cli session node default
[
  {
    "CreateIndex": 462,
    "ID": "d385ba9d-696e-4b98-5962-18bad549247e",
    "Name": "",
    "Node": "default",
    "Checks": [
      "serfHealth"
    ],
    "LockDelay": 0,
    "Behavior": "release",
    "TTL": "0"
  }
]
```

---

## renew

[API Reference](https://consul.io/docs/agent/http/session.html#session_renew)

Renew the given TTL session

### Basic Usage

```shell
Usage: consul-cli session renew [options] sessionId
```

### Examples

```shell
$ ./consul-cli session renew d385ba9d-696e-4b98-5962-18bad549247e
{
  "CreateIndex": 462,
  "ID": "d385ba9d-696e-4b98-5962-18bad549247e",
  "Name": "",
  "Node": "default",
  "Checks": [
    "serfHealth"
  ],
  "LockDelay": 0,
  "Behavior": "release",
  "TTL": "0"
}
```

