English | [简体中文](../zh-CN/verification.md)

# Development and verification

This document explains the checks you can run locally and how to verify the program on an isolated Linux host. Known defects are listed in the [known issues](known-issues.md).

## Local checks

Run from the repository root:

```sh
cargo fmt --all -- --check
cargo test --locked
cargo clippy --all-targets --locked -- -D warnings
cargo build --release --locked
```

The Makefile provides the `build`, `release`, `test`, `check`, `clippy`, `fmt-check` and `help` targets. `fmt` modifies the source code; the other checks do not reformat it.

The existing 7 integration tests cover loading the example configuration, basic validation, template variables, service lists, command execution, logging and the entry point of the environment check. The configuration tests are skipped when the example file is missing; the environment test is skipped on non-Linux platforms and does not necessarily fail when the check returns an error on Linux. A green result does not mean that networking or crash recovery has been verified.

On Linux, the environment check test creates and deletes `test-netns-check`, so run the tests only in an isolated environment. The test log uses the fixed path `/tmp/test-netns-r.log`; do not run several test instances at the same time.

## Verification on an isolated Linux host

Use a dedicated virtual machine or a disposable Linux container with iproute2 and the networking tools you need installed. Do not use production namespaces or a NIC that carries management traffic.

Use the example from the repository, [`config.example.simple.yaml`](../../conf/config.example.simple.yaml), rather than a local production configuration:

```sh
sudo ./target/release/netns-r --config conf/config.example.simple.yaml
```

The command keeps running in the foreground. In a second terminal, check:

```sh
sudo ip netns list
sudo ip netns exec demo-ns ip addr show
sudo ip netns exec demo-ns ip route show
sudo ip netns exec demo-ns ping -c 3 10.203.0.1
sudo ip netns pids demo-ns
```

The example only verifies connectivity between the namespace and the host side of the veth pair; it does not verify the public network, NAT or DNS. After pressing Ctrl+C in the first terminal, check that the namespace and `veth-demo-peer` have been deleted. If the program exits abnormally, first make sure the supervisor process has stopped, then run `--clean` with the same configuration and check for leftover resources by hand.

The following still need independent verification before a release: dual-stack NAT and DNS, raw-dev recovery, child process restart, rollback after a failed start, rejection of concurrent instances and side-effect-free dry-run. Several of these currently have known defects and must not be marked as passed.

## Docker build

The builder and runtime Dockerfiles for both architectures live in the [`docker/`](../../docker) directory. The build context is still the repository root, `.dockerignore` stays in the root directory, and the `COPY` source paths inside the Dockerfiles are unchanged:

```sh
make build-builder PLATFORM=arm64
make build-runtime PLATFORM=arm64
# Use PLATFORM=x86_64 on x86_64
```

Building the runtime image builds the matching builder image first. Cross-architecture builds depend on the emulation capabilities of your Docker environment; a successful image build does not mean that privileged Linux networking has been verified.

The runtime image starts a shell by default and does not start the network manager automatically. The two example configurations are at `/etc/netns-r/config.example.simple.yaml` and `/etc/netns-r/config.example.full.yaml`. Always pass `--config` explicitly when running it. Running a container with network namespace privileges is left to the tester to set up in an isolated environment; the ordinary image build stage does not perform such checks.

The old shell test scripts have been removed: they suffered from broken paths, a foreground supervisor that blocked later checks, and pipelines that masked failures. The original files are kept on the [`prototype` branch](https://github.com/onion83/netns-r/tree/prototype) and are not a current automated test entry point.

## Verification record

Before the cleanup on 2026-11-25, the 7 integration tests and strict Clippy passed on a local macOS machine; the format check failed and the Makefile had a syntax error. That round only reorganized the documentation, configuration entry points and build helper files, and did not touch the Rust runtime logic. Image sizes, performance figures and network test conclusions from the old reports are not verification evidence for the current version.

Re-check after the cleanup: the 7 integration tests, strict Clippy, the macOS release build, the CLI help, the documentation links and `git diff --check` all passed. The Makefile help and the Docker commands expanded correctly. The format check still failed because of pre-existing formatting differences in the Rust sources; the sources were not reformatted in that round. Docker image builds and privileged Linux network tests were not run.
