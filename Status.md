## status-leader

[API Reference](https://consul.io/docs/agent/http/status.html#status_leader)

Get the current raft leader

### Basic Usage

```shell
Usage: consul-cli status-leader [options]
```

### Examples

```shell
$ ./consul-cli status-leader
10.0.2.15:8300
```

---

## status-peers

[API Reference](https://consul.io/docs/agent/http/status.html#status_peers)

Get current Raft peer set

### Basic Usage

```shell
Usage: consul-cli status-peers [options]
```

### Examples

```shell
$ ./consul-cli status-peers 
10.0.2.15:8300
```