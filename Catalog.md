## Consul /catalog endpoint

| Subcommand | Synopsis |
| ---------- | -------- |
| [datacenters](#datacenters) | Get all the datacenters known by the Consul server |
| [node](#node)        | Get the services provided by a node |
| [nodes](#nodes)       | Get all the nodes registered with a given DC |
| [service](#service)     | Get the services provided by a service |
| [services](#services)    | Get all the services registered with a given DC |

## datacenters

[API Reference](https://consul.io/docs/agent/http/catalog.html#catalog_datacenters)

Get all the datacenters known by the Consul server

### Basic Usage

```shell
Usage: consul-cli catalog datacenters [options]
```

### Examples

```shell
$ consul-cli catalog datacenters
[
  "vagrant"
]
```

## node

[API Reference](https://consul.io/docs/agent/http/catalog.html#catalog_nodes)

Get the services provided by a node

### Basic Usage

```shell
Usage: consul-cli catalog node <node> [options]
```

### Examples

```shell
$ consul-cli catalog node default
{
  "Node": {
    "Node": "default",
    "Address": "192.168.242.55"
  },
  "Services": {
    "consul": {
      "ID": "consul",
      "Service": "consul",
      "Tags": [],
      "Port": 8300,
      "Address": ""
    },
    "docker": {
      "ID": "docker",
      "Service": "docker",
      "Tags": null,
      "Port": 0,
      "Address": ""
    }
  }
}
```

## nodes

[API Reference](https://consul.io/docs/agent/http/catalog.html#catalog_nodes)

Get all the nodes registered with a given DC

### Basic Usage

```shell
Usage: consul-cli catalog nodes [options]
```

### Examples

```shell
$ consul-cli catalog nodes
[
  {
    "Node": "default",
    "Address": "192.168.242.55"
  }
]
```

## service

[API Reference](https://consul.io/docs/agent/http/catalog.html#catalog_service)

Get the nodes providing a service

### Basic Usage

```shell
Usage: consul-cli catalog service <service> [options]
```

### Command Line Options

* `--tag`
  Service tag to filter on

### Examples

```shell
$ consul-cli catalog service consul
[
  {
    "Node": "default",
    "Address": "192.168.242.55",
    "ServiceID": "consul",
    "ServiceName": "consul",
    "ServiceAddress": "",
    "ServiceTags": [],
    "ServicePort": 8300
  }
]
```

## services

[API Reference](https://consul.io/docs/agent/http/catalog.html#catalog_nodes)

Get all the services registered with a given DC

### Basic Usage

```shell
Usage: consul-cli catalog services [options]
```

### Examples

```shell
$ consul-cli catalog services
{
  "consul": [],
  "docker": []
}
```
