## Consul /agent/check endpoint

| Subcommand | Synopsis |
| ---------- | -------- |
| [deregister](#deregister) |  Remove a check from the agent
| [fail](#fail) |        Mark a local check as critical
| [pass](#pass) |        Mark a local check as passing
| [register](#register) |    Register a new local check
| [warn](#warn) |        Mark a local check as warning

## register

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_check_register)

Register a check with the agent

### Basic Usage

```shell
Usage: consul-cli check register [options] checkName
```

### Command Line Options

* `--id`  
  The service ID. If `--id` is not provided then `checkName` is used. There cannot be duplicate IDs per agent so it may be necessary to specify an id

* `--http`  
  A URL to check every interval. Only one of `--http`, `--script` or `--ttl` can be specified

* `--script`  
  Path to a local command that is run every interval. Only one of `--http`, `--script` or `--ttl` can be specified

* `--ttl`  
  The duration that Consul will wait before marking the service as `critical`. In this mode, the application must update the status via the `pass`, `warn` or `fail` endpoints before the TTL expires. Only one of `--http`, `--script` or `--ttl` can be specified

* `--interval`  
  For `--http` and `--script` check types, the time between execution of the check.

* `--service-id`  
  Service ID to associate the check with

* `--notes`   
  Text description of the check

### Examples

```shell
$ ./consul-cli check register --id='test:ttl' --ttl=2m testTTL
```

---

## deregister

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_check_deregister)

Deregisters a check from the agent

### Basic Usage

```shell
Usage: consul-cli check deregister [options] checkId
```

### Examples

```shell
$ ./consul-cli check deregister 'test:ttl'
$
```

---

## pass

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_check_pass)

Mark a check as `passing`

### Basic Usage

```shell
Usage: consul-cli check pass [options] checkId
```

### Command Line Options

* `--note`  
  Text message to associate with the check status

### Examples

```shell
$ ./consul-cli check pass 'test:ttl'
$ ./consul-cli agent checks
{
  "test:ttl": {
    "Node": "default",
    "CheckID": "test:ttl",
    "Name": "testTTL",
    "Status": "passing",
    "Notes": "",
    "Output": "",
    "ServiceID": "",
    "ServiceName": ""
  }
}
```

---

## fail

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_check_fail)

Mark a check as `critical`

### Basic Usage

```shell
Usage: consul-cli check fail [options] checkId
```

### Command Line Options

* `--note`  
  Text message to associate with the check status

### Examples

```shell
$ ./consul-cli check fail 'test:ttl' 
$ ./consul-cli agent checks
{
  "test:ttl": {
    "Node": "default",
    "CheckID": "test:ttl",
    "Name": "testTTL",
    "Status": "critical",
    "Notes": "",
    "Output": "",
    "ServiceID": "",
    "ServiceName": ""
  }
}
```

## warn

---

[API Reference](https://consul.io/docs/agent/http/agent.html#agent_check_warn)

Mark a check as `warning`

### Basic Usage

```shell
Usage: consul-cli check warn [options] checkId
```

### Command Line Options

* `--note`  
  Text message to associate with the check status

### Examples

```shell
$ ./consul-cli check warn 'test:ttl' 
$ ./consul-cli agent checks
{
  "test:ttl": {
    "Node": "default",
    "CheckID": "test:ttl",
    "Name": "testTTL",
    "Status": "warning",
    "Notes": "",
    "Output": "",
    "ServiceID": "",
    "ServiceName": ""
  }
}
```


