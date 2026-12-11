English | [简体中文](../zh-CN/history.md)

# Changelog

This document records behavior changes and repository maintenance. How the program works today is described in the [design notes](design.md) and the [user guide](usage.md).

## Uncommitted: 2026-11-26 example configuration split

- Renamed `conf/config.example.yaml` to [`conf/config.example.simple.yaml`](../../conf/config.example.simple.yaml).
- Added [`conf/config.example.full.yaml`](../../conf/config.example.full.yaml): a fully commented example (raw-dev mode, three namespaces, default gateway, DNS and service lists).
- Updated the README and the usage, design and verification documents, the example paths in the runtime images, and the example path read by the integration tests.

## Uncommitted: 2026-11-25 repository cleanup

- The project files as they were before the cleanup were saved on the [`prototype` branch](https://github.com/onion83/netns-r/tree/prototype), snapshot commit [`3a4d5cc`](https://github.com/onion83/netns-r/commit/3a4d5cc).
- Added a root README and consolidated the documentation into usage, design, verification, history and known issues.
- Moved the generic example to `conf/config.example.yaml`; the former `prod.yaml` remains locally as the Git-ignored `conf/config.yaml`.
- Merged duplicate completion reports and test summaries; deleted the outdated CodeBuddy guide and the broken shell scripts.
- Simplified the Makefile, removed local deployment commands and updated the Docker configuration references.
- Moved the four Dockerfiles into `docker/`, and added Mermaid diagrams for the main flow and service monitoring to the design notes.
- Kept the prototype's dependency lock file; adjusted the ignore rules and the Docker build context.
- The Rust runtime logic is unchanged; known defects are documented explicitly, and historical test reports are not treated as verification results for this round.

## 2026-06-20: signal handling and network resource cleanup

Commit [`3876c00`](https://github.com/onion83/netns-r/commit/3876c00): fixes to signal handling, process cleanup and network resource configuration. SIGINT and SIGTERM now set a stop flag; SIGHUP only sets a flag and logs that reloading is not implemented yet. Cleanup terminates the processes inside a namespace before deleting it, and raw-dev mode tries to move the device back first.

## 2026-06-19: configuration and service management fixes

Commit [`f6ec679`](https://github.com/onion83/netns-r/commit/f6ec679): adjusted the NAT source address, log paths, environment variable injection, child process state detection and IPv6 NAT logic. [`d508902`](https://github.com/onion83/netns-r/commit/d508902) then added the prototype roadmap.

## 2026-06-19: initial prototype

Commit [`7b8acf7`](https://github.com/onion83/netns-r/commit/7b8acf7): YAML configuration, raw-dev and veth modes, service startup and supervision, namespace network configuration, plus early tests and Docker build files.

The more detailed original reports, plans, configurations and old test scripts can be read on the [`prototype` branch](https://github.com/onion83/netns-r/tree/prototype). The history describes the changes as they were made at the time; it does not mean the current behavior has been fully verified.
