# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

Entries prior to 2026-09-19 are back-filled from GitHub Release notes (RT #1484).

## [Unreleased]

### Changed

- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).


### Fixed

- The image builds again: journalctl is installed on Hummingbird's non-FIPS builder, signature checks still on, and copied into the FIPS image, working around the FIPS builder's failure to verify ML-DSA-87+Ed448 package signatures (a2314).
- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [0.4.0] - 2026-11-24

### Changed
- Gatehouse triage receives the review job's result (`review_result`), so a PR whose review died before posting anything is held instead of passing.
- Promote signs the image with the fleet cosign key (`sign: true`), because
  bootc hosts are moving to trust only signed `quay.io/crunchtools` images
  (crunchtools/rhel10-bootc-server#47). Needs the repo's `cosign-signing`
  environment to hold `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed weekly rebuild opens
  an issue instead of only emailing whoever last touched the cron line. A `v*`
  promote now also refuses an image whose `version` label names a different
  release of this repo; each release PR moves this image's label to the new
  version, so a release cut that way passes.

## [0.3.7] - 2026-11-17

### Security

- Bump dnspython 2.9.1 to 2.9.2 in `uv.lock` for CVE-2026-128089
  (GHSA-vvf4-9x63-8xvv, CVSS 7.5): unbounded WKS service numbers in
  `from_text()` could exhaust memory and CPU. It arrives transitively
  through email-validator.

## [0.3.6] - 2026-11-12

### Fixed

- `journal_query` now reads journalctl output incrementally and keeps only the
  newest 1 MiB, returning `truncated: true` when it drops older lines. The 0.3.5
  line cap did not bound bytes: 1000 lines at journald's 48KB line limit is ~48MB,
  and the server's heap never gave a large read back. Reproduced on 0.3.4: one
  62MB journal response raised anon memory from 73MB to 134MB permanently; 100×
  every read tool and 100× `unit_restart` on current code left it flat (#59).

## [0.3.5] - 2026-11-12

### Fixed

- `journal_query` now caps `lines` at 1000 (and floors it at 1), so one call can no
  longer materialise an unbounded amount of journal output in memory (#59).

## [0.3.4] - 2026-11-10

### Fixed

- Containerfile now installs dependencies from the committed, Dependabot-maintained
  `uv.lock` instead of letting `pip install .` resolve them fresh from
  pyproject's floor-pins. A new `lock` stage runs `uv export` to produce a
  frozen `requirements.txt`, and both installs in the builder stage use
  `--no-deps` so pip cannot re-resolve anything. Part of RT#1564.

## [0.3.3] - 2026-11-09

### Fixed

- `timer_list` no longer fails with `year must be in 1..9999, not 586524`.
  systemd writes UINT64_MAX into a USec property to mean "infinity" — a timer
  with no further elapse, a unit that has never run — and that value was being
  divided into a `datetime`. Infinity and 0 now render as `null`, as does any
  other value that is not a point in time. A timer whose properties cannot be
  read is listed with an `error` field instead of aborting the listing for
  every other timer on the host.

## [0.3.2] - 2026-11-08

### Security

- The documented container invocation no longer mounts `/etc/systemd/system`
  with `:Z`, and README and SECURITY.md now say why `:z`/`:Z` must never be
  used on it. Both relabel the host directory recursively, and on gloval that
  had rewritten the SELinux type of all 264 entries under
  `/etc/systemd/system` — every distro unit included, `sshd` and `dbus` among
  them — from `systemd_unit_file_t` to `container_file_t`, which any
  `container_t` process reaching the path can read. It also recurred on every
  container restart. The relabel bought nothing:
  `container_runtime_t`, which this server already runs as, can read and
  write `systemd_unit_file_t` directly. Verified on the host, with zero AVC
  denials after `restorecon -RF`.

## [0.3.1] - 2026-10-31

### Security

- Upgraded locked dependencies within their declared ranges to clear the
  advisories the fleet dependency audit found (authlib, dnspython, fastmcp, joserfc, opentelemetry-api, pyjwt).

## [0.3.0] - 2026-10-20

### Changed

- Container base images pinned to `quay.io/hummingbird/python:3.14*` instead of
  `latest`, which moved to Python 3.15.0 on 2026-10-20 (crunchtools/constitution#66).

## [0.2.1] - 2026-10-10

### Fixed
- A byte-array property (`InvocationID` in `unit_status` and `unit_show`) is
  returned in hex, as `systemctl show` prints it. It was Python's bytes repr
  (`b'\xe5\x1a...'`), which no reader could match against a journal and which
  a prompt-injection classifier reads as an escaped payload
  (crunchtools/trentina#411).

## [0.2.0] - 2026-10-10

### Added
- The ten tools that only read (`unit_list`, `unit_status`, `unit_show`,
  `journal_query`, `failed_units`, `list_jobs`, `timer_list`, `system_status`,
  `hostinfo`, `session_list`) publish `readOnlyHint: true`. A gateway uses it to
  decide whether an invalid optional argument may be dropped or must refuse the
  call (crunchtools/constitution#35). The eleven tools that start, stop, reload,
  enable, mask or write units stay unannotated.
- Tests pin every registered tool into `READ_ONLY` or `WRITES`, and check that a
  read-only tool calls only list/get D-Bus methods, runs `journalctl` with query
  options only, and writes nothing to the unit directory.

### Changed
- Inherits constitution v1.22.0; the workflow pins and the pre-commit hook rev
  move with it.
- Constitution is now a v1.18.0 manifest: only repo-specific facts remain;
  fleet and profile rules apply by reference.
- Constitution validation is pinned via `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

## [0.1.0] - 2026-09-19

First working release of mcp-systemd-crunchtools. Serves streamable-http on port
**8022**.

### Added
- 21 systemd D-Bus tools split out of `mcp-podman` (RT #1465): unit queries,
  lifecycle, unit-file state, unit-file write/remove, journal, jobs, timers,
  sessions, host and system status.

### Security
- Unlike the `service_*` tools they replace, these are not restricted to units
  whose `ExecStart` mentions `/usr/bin/podman`. The wider scope is guarded by a
  protected-unit denylist instead (`SYSTEMD_EXTRA_PROTECTED_UNITS` extends it,
  never shrinks it).
