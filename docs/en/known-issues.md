English | [简体中文](../zh-CN/known-issues.md)

# Known issues and future work

This list is based on a code review on 2026-11-25. Apart from the cleanup of the documentation and build entry points, the runtime problems below are still unfixed. See the [design notes](design.md) for how the affected parts work, and the [verification guide](verification.md) for what has and has not been tested.

## Priority items before a release

| Issue | Current impact | Direction of the fix |
| --- | --- | --- |
| dry-run has side effects | The environment check, recovery, clean and the no-DNS branch can still modify the system | Bring every change into a unified execution plan, and add regression tests proving there are no side effects |
| Active instance misjudged as stale | A second instance may clean up the resources of the first one | Exclusive lock, reliable process identity and resource ownership |
| Insufficient name and configuration validation | Path concatenation, duplicate names, interface length and invalid CIDRs are not fully rejected | Complete all validation before any system change |
| No unified rollback after a failed start | Partially created network, firewall rule or service leftovers | Track the created resources and roll them back in order |
| Restart backoff overflow | Panic or abnormal wait times after prolonged failures | Cap the exponent and use saturating counters |
| Configuration and behavior diverge | The default log file is not inherited; the namespace-level `env` is not applied | Define the inheritance semantics and add tests |
| Inconsistent cleanup and command error handling | Some failures are only logged or ignored; repeated cleanup may return errors | Distinguish not-found, failure and success, and keep the error evidence |
| Insufficient automated verification | The current tests cannot prove that the network lifecycle is correct | Isolated Linux tests, fault injection, CI |

One release cleanup item remains: the maintainer still has to confirm the result of the documentation and file cleanup. The project is released under the [MIT License](../../LICENSE); the full text is in `LICENSE` at the repository root.

## Candidate features

The following items come from the [prototype roadmap](https://github.com/onion83/netns-r/blob/prototype/docs/ROADMAP.md); no implementation order is committed:

- Graceful stop: SIGTERM, a grace period, then SIGKILL as a last resort;
- Configuration reload: define what SIGHUP adds, updates and removes, and how failures are recovered;
- VLAN sub-interfaces: decide who creates, reuses and cleans them up after a design review;
- Service health checks, dependency ordering and status observability;
- Event-driven process monitoring;
- nftables, or optimizations based on rule sets;
- Structured dry-run output, metrics and the state persistence that turns out to be necessary.

Performance work should measure first and choose an approach afterwards; unverified percentage gains from the old reports are not kept.
