English | [简体中文](../zh-CN/usage.md)

# User guide

This guide covers configuration, the command line, running and cleaning up the program. For the internal structure see the [design notes](design.md); for testing on Linux see the [verification guide](verification.md).

## 1. Prepare a configuration

Run from the repository root:

```sh
cp conf/config.example.simple.yaml conf/config.yaml
cargo build --release --locked
```

The `conf/` directory ships two examples:

- [`config.example.simple.yaml`](../../conf/config.example.simple.yaml): a minimal veth example with one namespace and one `sleep` service. It configures no NAT and can run as-is in an isolated environment.
- [`config.example.full.yaml`](../../conf/config.example.full.yaml): a fully commented example in raw-dev mode, with three namespaces and default gateway, DNS and service lists. Device names, addresses and service commands must be changed to match your environment.

`conf/config.yaml` is the local configuration and is not tracked by Git. If you already have a configuration of your own, keep and edit it rather than overwriting it. By default the program looks for `netns-r.yaml` in the current working directory; this guide always passes `--config conf/config.yaml` explicitly.

Real network operations are Linux-only. They require root and iproute2; NAT additionally requires iptables, and IPv6 NAT requires ip6tables. The parent directory of the global log file must exist beforehand.

## 2. Configuration structure

The top level contains `global`, `default` and `netns-list`. Boolean fields accept `true`/`false` and the strings `yes`/`no`; standard YAML booleans are recommended.

| Field | Current behavior |
| --- | --- |
| `global.supervisord.enable` | `true`: supervise the services in the foreground; `false`: the main process exits after starting them |
| `global.supervisord.check-interval` | Interval between service checks, in seconds; must be greater than 0 |
| `global.log.level` | `debug`, `info` or `error`; any other value falls back to `info` |
| `global.log.path` | Path of the main log; written in append mode |
| `default.use-raw-dev` | Selects raw-dev or veth mode globally |
| `default.outbound-dev` | Default NAT outbound device in veth mode; optional |
| `default.network` | Default gateways and DNS; use `{}` when there are no defaults |
| `default.service-list` | Used by namespaces without a service list of their own; may be `[]` |
| `netns-list[].name` | Namespace name; you must make sure it is unique and contains no path characters |
| `netns-list[].network` | Interface, addresses, gateways, DNS and optional outbound device overrides |
| `netns-list[].service-list` | Replaces the default service list as a whole; `[]` starts no services |

The parser currently accepts `default.log-file` and namespace-level `env`, but the runtime does not apply them. Configure `log-file` and `env` explicitly on each service.

### veth mode

`veth-demo` in the example lives inside the namespace, and the automatically created `veth-demo-peer` lives on the host. The host side gets its address from the gateway combined with the prefix length of the namespace address. Choose an independent, non-conflicting subnet; the gateway must be inside that subnet.

Both the interface name and the name with the `-peer` suffix appended must satisfy the Linux interface name length limit (15 bytes at most).

To use IPv6, add the following under `network`:

```yaml
ipv6-address: fd00:203::2/64
ipv6-gateway: fd00:203::1
```

To configure outbound NAT, set `outbound-dev` in `default` or in the namespace's `network`. The program adds a MASQUERADE rule and enables forwarding on the host; it does not resolve the host firewall's FORWARD policy for you. The current NAT path requires an IPv4 address; an IPv6-only NAT configuration is not supported.

### raw-dev mode

Set `default.use-raw-dev` to `true` and set `network.raw-dev` for each namespace. The program moves an existing interface into the namespace and creates no veth pair or NAT. Only use interfaces dedicated to isolation, and do not move a NIC that is carrying your management connection.

During cleanup the program tries to move the interface back to the network namespace of PID 1. Inside a container, that is not necessarily the network namespace of the physical host.

### Gateways and DNS

Namespace-level gateways and outbound devices take precedence over `default`. When DNS is not configured, `default.network.dns-servers` is inherited; an explicit `[]` disables the dedicated DNS configuration for that namespace.

When DNS servers are configured, the program writes `/etc/netns/<name>/resolv.conf` and appends `timeout:1 attempts:1 rotate single-request-reopen`. When there are none, it removes an existing dedicated `resolv.conf`; it does not turn off DNS resolution of the network itself.

## 3. Service configuration

```yaml
service-list:
  - name: idle
    command: "sleep 86400"
    log-file:
      path: /tmp/netns-$(netns)-$(service).log
    env:
      - name: EXAMPLE_VALUE
        value: demo
```

Commands run through `ip netns exec <name> sh -c <command>`. Treat the configuration file as executable code and only load trusted configuration. Commands and log paths support `$(netns)` and `$(service)` substitution.

The service environment automatically includes `NETNS_NAME` and `SERVICE_NAME`, which override environment variables of the same name configured on the service. Environment values themselves are not template-substituted.

Setting `log-file: false`, `log-file: no` or `null`, or omitting the field, disables file redirection for that service; the standard output and error of the child process are not shown in the main program's terminal by default. Specify a service log path when you need the output recorded.

## 4. Command line

| Option | Default value / meaning |
| --- | --- |
| `-c, --config <PATH>` | `netns-r.yaml` |
| `-l, --log-level <LEVEL>` | Uses the log level from the configuration when omitted |
| `--dry-run` | Prints the planned commands; currently still has side effects, see the [known issues](known-issues.md) |
| `--clean` | Cleans up namespaces, processes, DNS and related network resources according to the configuration |
| `--pidfile <PATH>` | `/run/netns-r.pid` |
| `--statefile <PATH>` | `/run/netns-r.state` |
| `-h, --help` | Show help |
| `-V, --version` | Show the version |

Run it in an isolated Linux environment:

```sh
sudo ./target/release/netns-r --config conf/config.yaml
```

In supervised mode the main process keeps running. SIGINT and SIGTERM tell the monitor loop to exit, after which cleanup runs; cleanup currently sends SIGKILL directly to the processes inside the namespace and offers no grace period for a graceful stop. SIGHUP only logs that reloading is not implemented yet, and the configuration is not read again.

In one-shot mode the main process exits after spawning the child processes, and the namespaces and services stay. It does not wait for the services to become ready, nor does it guarantee that they actually started. Clean up explicitly:

```sh
sudo ./target/release/netns-r --config conf/config.yaml --clean
```

Do not start another instance or run a cleanup while a supervised instance is still running, and do not combine `--clean` with `--dry-run`. `--clean` may return an error because a namespace no longer exists; it is not idempotent at the moment.

## 5. Operational boundaries

The program replaces namespaces that have the same name and kills the processes inside them; it writes DNS and log files; in NAT mode it changes the host firewall and the forwarding switches. Cleanup does not restore the previous forwarding switches, and the original network configuration is neither saved nor restored in full.

The current version has no side-effect-free pre-check command that is safe to use in production. Before deploying, test in an isolated Linux environment following the [verification guide](verification.md), and review the [pre-release issue list](known-issues.md).
