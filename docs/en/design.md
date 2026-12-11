English | [简体中文](../zh-CN/design.md)

# Design notes

This document describes how netns-r is put together. For day-to-day commands see the [user guide](usage.md); for what is still broken see the [known issues](known-issues.md).

## Goals and scope

The program creates Linux network namespaces from a single YAML configuration, configures their networking and starts services. The current implementation calls the system `ip`, `iptables`, `ip6tables` and `sysctl` tools; it does not use netlink directly and provides no container images or filesystem isolation.

## Project layout

```text
netns-r/
├── README.md                        # Project entry point (Simplified Chinese)
├── README.en.md                     # English README
├── CODEBUDDY.md                     # Guidance for the CodeBuddy coding agent
├── LICENSE                          # MIT license
├── Cargo.toml / Cargo.lock          # Package manifest and dependency lock file
├── Makefile                         # Shortcuts for build and checks
├── .dockerignore                    # Exclusions for the root build context
├── docker/                          # arm64 / x86_64 build and runtime images
├── conf/
│   ├── config.example.simple.yaml   # Minimal veth example
│   ├── config.example.full.yaml     # Fully commented example (raw-dev, several namespaces)
│   └── config.yaml                  # Local configuration, ignored by Git
├── docs/
│   ├── zh-CN/                       # Simplified Chinese documentation
│   ├── en/                          # English documentation
│   └── netns-r-cli-screenshot.png   # Screenshot used by both READMEs
├── src/                             # Rust implementation
└── tests/integration.rs             # Basic integration tests
```

## Module responsibilities

| Module | Responsibility |
| --- | --- |
| `main.rs` | CLI, startup order, signal handling and the cleanup entry point |
| `config.rs` | YAML parsing, basic validation, template substitution and service list selection |
| `env_check.rs` | System information, permissions, iproute2 and namespace capability checks |
| `command.rs` | System command execution, exit status and dry-run output |
| `netns.rs` | Namespaces, devices, addresses, routes, NAT and DNS |
| `supervisor.rs` | Service child processes, state checks and restarts |
| `pidfile.rs` | PID and namespace state files, and recovery after an abnormal exit |
| `log_system.rs` | Terminal and append-only file logging |
| `lib.rs` | Exposes the public modules to the integration tests |

## Current execution flow

```mermaid
flowchart TD
    entry([CLI entry]) --> config[Read YAML and initialize logging]
    config --> validate[Environment check and config validation]
    validate --> clean{"--clean given?"}
    clean -->|yes| cleanup[Clean up network resources and PID / state files]
    cleanup --> done([Exit])
    clean -->|no| stale{Stale state detected?}
    stale -->|yes| recover[Run recovery cleanup]
    stale -->|no| signals[Register signal handlers]
    recover --> signals
    signals --> dry{"--dry-run given?"}
    dry -->|yes| preview[Print network and service commands]
    preview --> done
    dry -->|no| stopped{Stop signal already received?}
    stopped -->|yes| done
    stopped -->|no| state[Write PID and namespace state files]
    state --> network[Create namespaces and configure networking]
    network --> mode{Supervision enabled?}
    mode -->|yes| supervisor[Start services and enter the monitor loop]
    supervisor --> shutdown[Clean up network resources after a stop signal]
    mode -->|no| oneshot[Start services, keep network and child processes]
    shutdown --> remove[Remove PID / state files]
    oneshot --> remove
    remove --> done
    network -. creation fails .-> failure([Returns an error, may leave resources behind])
    supervisor -. startup or monitoring fails .-> failure
```

This diagram describes the actual code and must not be read as a transactional guarantee. The environment check and recovery happen before the dry-run decision, and an error return from a failed network or service start can bypass the normal cleanup.

## Network resources

In veth mode the program creates a pair of interfaces for each namespace. The host side is named `<veth-dev>-peer` and gets the configured gateway as its address. When an outbound device is specified, a MASQUERADE rule for the source CIDR is added and forwarding is enabled. Addresses and subnets of multiple namespaces must be kept free of conflicts by the user.

raw-dev mode moves an existing device. Cleanup first tries to move it back to the network namespace of PID 1, then terminates the processes inside the namespace and deletes the namespace. DNS lives under `/etc/netns/<name>/`.

Existing resources carry no ownership marker. Names, identical firewall rules and other management tools may conflict, so safe concurrent management is not supported.

## Service lifecycle

Services are keyed as `namespace/service`. Supervised mode holds the `Child` handle and uses `try_wait()` to detect exits instead of relying on the PID alone. The check interval comes from the configuration, while the stop flag is checked about once a second; the two are not the same period.

Failed services use exponential backoff based on the retry count, intended to cap the wait at 60 seconds, but the current power operation can still overflow. Actual restarts are also bounded by the check interval. SIGHUP does not trigger a configuration reload yet.

One-shot mode only spawns child processes and does not check their final exit status. Commands are interpreted by a shell, so the configuration is both a network declaration and an execution privilege boundary.

The service state changes in the monitor loop are shown below. Whether a restart actually happens on each pass is still decided by the configured check interval.

```mermaid
flowchart TD
    start[Service starts] --> running[Running: Child handle held]
    running --> check[Check interval reached, call try_wait]
    check -->|still running| running
    check -->|exited or check failed| failed[Failed: retry count and time recorded]
    failed --> ready{Backoff elapsed?}
    ready -->|no, check again next time| failed
    ready -->|yes| restart[Try to start the service again]
    restart -->|success| running
    restart -->|failure, retry count increased| failed
    signal[SIGINT / SIGTERM] --> flag[Set the stop flag]
    flag --> exitloop[Monitor loop exits]
    exitloop --> cleanup[Main flow cleans up namespaces and services]
```

## State and recovery

The PID file records the PID of the main process; the state file records the names of the namespaces that are about to be created. They are not an exclusive lock and do not record the full resource configuration. A normal one-shot start also deletes both files on exit, even though the network and services still exist.

The current recovery logic misjudges the namespaces of an active instance as stale, so starting several instances is not supported. See the [known issues](known-issues.md) for the direction of the fix and for other operational limits. How to run and clean up the program is covered in the [user guide](usage.md).
