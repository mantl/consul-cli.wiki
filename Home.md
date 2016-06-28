> [Wiki](Home) 

consul-cli is a command line interface to the [Consul](https://www.consul.io) [HTTP API](https://consul.io/docs/agent/http.html)

See one of:

* [Common Command Line Options](#common-command-line-options)
* [ACL Commands](#acl-commands)
* [Agent Commands](#agent-commands)
* [Catalog Commands](#catalog-commands)
* [Check Commands](#check-commands)
* [Coordinate Commands](#coordinate-commands)
* [Health Commands](#health-commands)
* [KV Commands](#kv-commands)
* [Service Commands](#service-commands)
* [Session Commands](#session-commands)
* [Status Commands](#status-commands)

## Common Command Line Options

* `--consul`  
  Address of the Consul agent in the form `hostname:port`. The default
is `127.0.0.1:8500`. Can also be set with the environment variable
`CONSUL_HTTP_ADDR`

* `--ssl`  
  Use HTTPS when connecting to the Consul agent. The default is `false`.
Can also be set with the environment variable `CONSUL_HTTP_SSL`

* `--ssl-verify`  
  Verify certificates when connecting via SSL. The default is `true`.
Can also be set with the environment variable `CONSUL_HTTP_SSL_VERIFY`

* `--ssl-cert`  
  Path to an SSL client certificate to use to authenticate to the consul server. Useful if the consul server "verify_incoming" option is set. 

* `--ssl-ca-cert`
  Path to a CA certificate file, containing one or more CA certificates to use to validate the certificate sent by the consul server to us. This is a handy alternative to setting --ssl-verify=false if you are using your own CA.

* `--auth`  
  The basic authentication username (and optional password), separated by a colon. Can also be set with the environment variable `CONSUL_HTTP_AUTH`

* `--token`  
  The Consul API token. Can also be set with the environment variable `CONSUL_HTTP_TOKEN`

* `--datacenter`  
  The data center to query. By default the data center of the agent is used.

## ACL Commands

Interface to the [/v1/acl endpoint](https://consul.io/docs/agent/http/acl.html)

* [acl clone](ACL#clone) - Create a new token from an existing one
* [acl create](ACL#create) - Create an ACL
* [acl destroy](ACL#destroy) - Destroy an ACL
* [acl info](ACL#info) - Query an ACL token
* [acl list](ACL#list) - List active ACL tokens
* [acl update](ACL#update) - Update an ACL

## Agent Commands

Interface to the [/v1/agent endpoint](https://consul.io/docs/agent/http/agent.html)

* [agent checks](Agent#checks) - Get the checks the agent is managing
* [agent force-leave](Agent#force-leave) - Force the removal of a node
* [agent join](Agent#join) - Trigger the local agent to join a node
* [agent maintenance](Agent#maintenance) - Manage node maintenance mode
* [agent members](Agent#members) - Get the members as seen by the serf agent
* [agent self](Agent#self) - Get the node configuration
* [agent services](Agent#services) - Get the services the agent is managing

## Catalog Commands

Interface to the [/v1/catalog endpoint](https://consul.io/docs/agent/http/catalog.html)

* [catalog datacenters](Catalog#datacenters) - Get all datacenters known by the Consul agent
* [catalog node](Catalog#node) - Get the services provided by a node
* [catalog nodes](Catalog#nodes) - Get all nodes registered in a given DC
* [catalog service](Catalog#service) - Get the nodes providing a service
* [catalog services](Catalog#services) - Get all services registered in a given DC 

## Check Commands

Interface to the [/v1/agent/check endpoint](https://consul.io/docs/agent/http/agent.html#agent_check_register)

* [check deregister](Check#deregister) - Remove a check from the agent
* [check fail](Check#fail) - Mark a local check as critical
* [check pass](Check#pass) - Mark a local check as passing
* [check register](Check#register) - Register a new local check
* [check warn](Check#warn) - Mark a local check as warning

## Coordinate Commands

Interface to the [/v1/coordinate endpoint](https://www.consul.io/docs/agent/http/catalog.html)

* [coordinate datacenters](Coordinate#datacenters) - Queries for WAN coordinates of Consul servers
* [coordinate nodes](Coordinate#nodes) - Queries for LAN coordinates of Consul servers

## Health Commands

Interface to the [/v1/health endpoint](https://consul.io/docs/agent/http/health.html)

* [health checks](Health#checks) - Get the health checks for a service
* [health node](Health#node) - Get the health info for a node
* [health service](Health#service) - Get nodes and health info for a service
* [health state](Health#state) - Get the checks in a given state

## KV Commands

Interface to the [/v1/kv endpoint](https://consul.io/docs/agent/http/kv.html)

* [kv bulkload](KV#bulkload) - Bulk write multiple keys and values from a JSON file
* [kv delete](KV#delete) - Delete a path
* [ke keys](KV#keys) - List K/V Keys
* [kv lock](KV#lock) - Lock a node
* [kv read](KV#read) - Read a value
* [kv unlock](KV#unlock) - Unlock a node
* [kv watch](KV#watch) - Watch a node for changes
* [kv write](KV#write) - Write a value

## Service Commands

Interface to the [/v1/agent/service endpoint](https://consul.io/docs/agent/http/agent.html#agent_service_register)

* [service deregister](Service#deregister) - Remove a service from the agent
* [service maintenance](Service#maintenance) - Manage maintenance mode on a service
* [service register](Service#register) - Register a new local service

## Session Commands

Interface to the [/v1/session endpoint](https://consul.io/docs/agent/http/session.html)

* [session create](Session#create) - Create a session
* [session destroy](Session#destroy) - Destroy a session
* [session info](Session#info) - Get information on a session
* [session list](Session#list) - List active sessions for a datacenter
* [session node](Session#node) - Get active sessions for a node
* [session renew](Session#renew) - Renew the given session

## Status Commands

Interface to the [/v1/status endpoint](https://consul.io/docs/agent/http/status.html)

* [status leader](Status#leader) - Get the current Raft leader
* [status peers](Status#peers) - Get the current Raft peer set
