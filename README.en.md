English | [简体中文](README.md)

# netns-r

`netns-r` is a network namespace management tool for Linux, written in Rust. **With a single YAML configuration, it places network uplinks, routes, DNS and service processes into their own independent network environments.**

It is useful when one Linux host is connected to several ISP lines and runs multiple sets of network probing services, or when you need to build isolated network test environments.

![Terminal output of netns-r starting several namespaces in raw-dev mode](docs/netns-r-cli-screenshot.png)

## The problem it solves

With multiple uplinks, every program shares the host's routing table and DNS by default. Giving different services their own network environment normally means combining `ip netns`, interface migration, address and route configuration, DNS files, NAT rules and service start commands by hand. As lines and services multiply, these scripts tend to be duplicated and configurations are easily missed.

`netns-r` gathers these steps into a configuration file and a single startup flow:

| Scenario | What the program provides |
| --- | --- |
| One host is connected to several ISPs and needs to run probing or production services separately for each | Creates a network namespace for each group of services, and configures the interface, address, default route and DNS for each |
| The same set of services has to run in several network environments | Reuses the default service list, generates commands and log paths from `$(netns)` and `$(service)`, and overrides the services of individual namespaces when needed |
| A test needs its own address and route environment | Creates a veth pair; for outbound access, a host uplink can be specified and NAT configured |
| A service has to be restarted after it exits | Offers a foreground supervised mode that checks whether child processes have exited and tries to restart them; a one-shot start is supported as well |

For example, on a host connected to three ISP lines, each line can get a dedicated interface and namespace, and the same set of probing services can be started in all three namespaces. Each service reaches the network through its own route, and logs are kept per namespace, which makes it easy to compare how the lines behave.

## Key features

- **Network and services in one place**: from namespaces, interfaces, addresses and routes to DNS and service startup, everything is described in a single YAML file.
- **Two interface modes**: raw-dev moves an existing interface into the namespace and suits dedicated lines; veth creates a virtual link between the host and the namespace and can be combined with NAT through a host uplink.
- **Dual-stack networking**: configure IPv4 and IPv6 addresses and default routes, with matching NAT rules added as configured.
- **Less repetition**: default gateways, DNS, uplink and service lists, plus per-namespace overrides; service commands and log paths support variable substitution.
- **Lightweight process management**: a small supervisord-like supervisor is built in. With supervision enabled, a managed program is restarted automatically when it exits, without pulling in any extra process manager.

Network namespaces isolate the network stack; they do not provide a full container filesystem or privilege isolation. The multi-uplink result depends on correct interface and route configuration. The program does not do automatic route selection, load balancing or line failover.

## Quick start

```sh
cargo build --release --locked
./target/release/netns-r --help
cp conf/config.example.simple.yaml conf/config.yaml
```

The `conf/` directory ships two examples:

- [`config.example.simple.yaml`](conf/config.example.simple.yaml): a minimal example that creates one veth namespace and starts a `sleep` service, without outbound NAT;
- [`config.example.full.yaml`](conf/config.example.full.yaml): a fully commented example that uses raw-dev mode, several namespaces, default DNS and a default service list. Device names, addresses and service commands must be changed to match your environment.

Read the [user guide](docs/en/usage.md) and make sure the namespace names and subnets do not conflict with the existing environment, then run on an isolated Linux test machine:

```sh
sudo ./target/release/netns-r --config conf/config.yaml
```

The simple example only verifies the network configuration inside the namespace. Real runs need root and iproute2; NAT additionally requires iptables, and IPv6 NAT requires ip6tables.

The current version is still a prototype: repeated starts, rollback after failure and dry-run have known problems. `--dry-run` is not guaranteed to be side-effect-free; do not use it as a safe pre-check in production. See the [known issues](docs/en/known-issues.md).

## Documentation

- [User guide](docs/en/usage.md): configuration, CLI, running and cleanup;
- [Design notes](docs/en/design.md): modules, execution flow and resource lifecycle;
- [Development and verification](docs/en/verification.md): local checks and verification on an isolated Linux host;
- [Known issues and future work](docs/en/known-issues.md): what has to be done before a release;
- [Changelog](docs/en/history.md): behavior changes and maintenance records.

## Build and verification

```sh
cargo test --locked
cargo clippy --all-targets --locked -- -D warnings
cargo build --release --locked
```

The project locks dependencies with `Cargo.lock`. Compiling and basic tests on macOS are no substitute for Linux network verification. For the Docker build entry points see the [development documentation](docs/en/verification.md).

## License

This project is released under the [MIT License](LICENSE): you are free to use, modify, distribute and use it commercially, as long as the copyright and permission notices are kept in copies. The software is provided as is, without any warranty.
