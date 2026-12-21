# Changelog

## [4.1.1] - 2026-12-21

- Security update of Go and its dependencies. Scanners flagged the 4.1.0 binaries for CVE-2026-33814 and CVE-2026-39821 in `golang.org/x/net` v0.39.0. With the versions below, `govulncheck` reports no known vulnerabilities (4.1.0: 13 with reachable code):
  - `golang.org/x/net` v0.65.0 (was v0.39.0), together with `golang.org/x/sys` v0.51.0, `golang.org/x/term` v0.49.0 and `golang.org/x/text` v0.45.0;
  - `github.com/moby/spdystream` v0.5.1 (was v0.5.0), which fixes CVE-2026-35469 in the SPDY streams used for Kubernetes collections;
  - DDC is built with Go 1.27.5 (was 1.27.4), which fixes the standard-library advisories of that release.

## [4.1.0] - 2026-11-12

- **macOS 13 Ventura or newer is now required** (was macOS 11). DDC is built with Go 1.27.4. `godebug default=go1.24` keeps Go 1.24's runtime defaults, so TLS, certificate and URL handling behave as before.
- Failed RocksDB viewer exports are now reported. Before, an export that failed only left an ERROR line in ddc.log, and the collection still reported 100% success. This includes queries-perf when the connection dropped, and any cluster-stats, `sys.*` or WLM export. Failures now appear:
  - on the node status line (`FAILED:`);
  - in a new `summary.json` field (`failedCollections`);
  - in the `FAILED COLLECTIONS:` section of the ddc.log summary.
- The success rate now counts failed exports and memory-guard skips as failed attempts. It is printed truncated rather than rounded, so 1999/2000 reads `99.9%`, not `100.0%`.
- An export whose RocksDB store doesn't exist in the catalog, such as WLM on clusters without WLM, is logged as "not available in this catalog" (INFO). It is not an error.
- queries-perf no longer runs a pre-flight `-count`. The count scanned the catalog a second time only to show a percentage, could run for hours, and could fail without any error. Progress now shows the number of queries collected. ddc.log warns when queries-perf runs without a day limit.
- On SSH, kubectl and local collections, error output from the remote command is no longer saved as queries-perf data. It goes to ddc.log and becomes the failure reason. On the Kubernetes API transport, failed exports include the viewer's error message.
- The help text and README now say that 0 means "no limit" for the `--*-num-days` flags. For `--queries-perf-num-days`, that means the full job history, which can take hours on large catalogs.
- `--collector-timeout` is deprecated: it never had an effect. It is still accepted but hidden from `--help`, and using it prints a deprecation warning.
- While a collection runs, DDC asks macOS and Windows not to idle-sleep. Closing the lid or choosing Sleep still puts the machine to sleep, and there is no keep-awake on Linux.
- Development tooling: golangci-lint v2.15.0 and gosec v2.30.0. The bootstrap scripts build both with the Go 1.27.4 toolchain.

## [4.0.7] - 2026-10-21

- Re-vendored dremio-rocksdb-viewer 1.1.0. Every `sys.*` export now streams instead of holding all rows in memory. Before, `sys.jobs_recent` on a large catalog could grow the viewer inside the Dremio coordinator container until Kubernetes OOM-killed the pod. Output is byte-identical to the previous binaries.
- `sys.jobs_recent` is now collected for a time window instead of every retained job (30 days by default in Dremio):
  - standard mode passes `-days` equal to the queries-perf day count, capped at 7 (7 when queries-perf is off);
  - diagnosis mode passes `--start-date`/`--days` unchanged.
- The viewer's new memory guard stops it with exit code 3 before the coordinator container nears its memory limit. DDC then discards that export, including partial queries-perf files, logs the guard's message, and continues with the next item. It never retries. Guard skips are reported in a new `summary.json` field (`memoryGuardSkips`), in a `MEMORY GUARD SKIPS:` section of the ddc.log summary, and on the node status line (`MEMORY GUARD:`).
- Viewer exports (cluster-stats, system tables, WLM) now stream to disk instead of being buffered in DDC's memory, and a file is only kept once its export completes. On Kubernetes they run without keepalive pings and end with an end-of-stream marker, so a cut-off export is detected. The exception is `wlm_cluster_usage`, which can be silent for hours and keeps the pings. **Output changes:** these files now end with a newline, and on Kubernetes the viewer's stderr goes to ddc.log instead of into the files.
- SSH, local and kubectl collections no longer hang on output lines longer than 64 KiB, such as very long SQL in `sys.views` or `sys.jobs_recent`. Lines up to 64 MiB are accepted, and longer ones fail with an error.
- ddc.log records which dremio-rocksdb-viewer version the collection used.

## [4.0.6] - 2026-09-29

- Kubernetes collections over slow links no longer skip `queries.*.json.gz` archives and server logs (#339). File streams now use a SPDY exec connection without keepalive pings: client-go's 5 s ping reaching the API server after the remote `gzip`/`cat` had exited made the Linux kernel reset the connection and drop the file's tail, which client-go reported as success.
- Truncated file transfers are no longer accepted silently on any transport: a stream shorter than the remote file is retried (a file rotated between discovery and streaming is still accepted), and JFR, heap-dump and async-profiler artifacts are retried up to 3 times before their remote temp file is removed.
- queries-perf on Kubernetes streams without keepalive pings and ends with an end-of-stream marker. An export cut short keeps its records and is reported as INCOMPLETE on the node status line, in ddc.log and in `summary.json` (`incompleteCollections`). The viewer's stderr now goes to ddc.log instead of into the queries-perf files.
- The collection summary's success rate now counts skipped files, and skipped entries in ddc.log name their pod/host.

## [4.0.5] - 2026-07-23

- `server.out` is now collected as part of server logs (#337). It follows the existing server-log rules, is exempt from the date-range filter (its mtime reflects the last restart, not content age), and is also discovered from `DREMIO_LOG_DIR` when that differs from the resolved log directory. TUI label renamed to "Server logs & out".
- `wlm_cluster_usage` collection is now disabled by default in both modes (#338). It scans every profile in the RocksDB catalog and can dominate collection time on large KV stores. Enable it with the new `--collect-wlm-cluster-usage` flag (also a TUI toggle); the cheap WLM exports (queues, rules, engines) remain on by default under `--collect-wlm`.
- Re-vendored dremio-rocksdb-viewer binaries with #338 performance fixes: `wlm_cluster_usage` uses a single-pass extractor (78.9s → ~46s on a 430k-profile catalog), and `queries_perf` with a date range skips out-of-range records before the full parse (up to 7x faster depending on window size). Output is byte-identical to the previous binaries.

## [4.0.4] - 2026-07-06

- Updated dremio-rocksdb-viewer binaries with queries-perf metric extraction fixes, validated against Dremio 24.3/25.0/26.1 catalogs. **Value changes in `queries-perf.*.json` — downstream dashboards and thresholds need re-baselining:**
  - ~82 previously always-zero operator-metric columns now populate (I/O read/cache, network volume, spill, OOB, pruning, join detail, expressions, small-files).
  - ~20 duration columns were 1,000,000x too small and are now correct (`cpu_sleeping_*`, `cpu_run_duration_*`, `cpu_efficiency_ratio`, `mem_blocked_*`, `net_blocked_*`, `blocked_*`, `setup_duration_sum_ms`, `setup_finish_duration_sum_ms`). Historical exports of these columns are invalid; do not trend old vs new values.
  - `query_output_records`/`query_output_bytes` now report the root (SCREEN) operator instead of a possibly intermediate one; `io_read_time_avg_ms` is now a read-count-weighted average; `io_total_bytes_read`/`io_local_bytes_read` now populate on Dremio 26.1+.
  - New `query_attempt` column: reattempted queries emit one row per attempt — aggregate by query_id prefix or filter on the final attempt to avoid double-counting.
  - Other fixes: corrupt/partial records no longer abort the export; `sys.roles` role_type, `sys.privileges` unknown bits, `sys.reflection_dependencies` phantom rows, `sys.refreshes` partitions, and `wlm_engines` auto-start/stop and stateChangeTime fields corrected.

## [4.0.3] - 2026-07-06

- Rebuilt dremio-rocksdb-viewer binaries with a metrics-map extraction fix: ~82 ordinal-keyed performance metric columns in queries-perf (I/O, network, spill, join, pruning) were always zero because the per-operator metric-name map was never decoded.
- Fixed the release pipeline's GitHub App authentication: the installation token is now minted right before `gh release create` (the ~60-minute build outlived the 1-hour token TTL), with a fail-fast credential preflight before the build.
- README restructured: standard (safe, passive) mode now precedes diagnosis everywhere, with a prominent warning not to use diagnosis unless Dremio Support asks.

## [4.0.2] - 2026-06-25

- Log directory is now autodetected from the running Dremio process (`-Ddremio.log.path`, then `DREMIO_LOG_DIR`) in CLI mode as well as the TUI, before falling back to probing. Fixes server logs and `queries.json` being missed when Dremio logs to a non-default path.
- RocksDB-viewer collections (cluster-stats, system-tables, WLM, queries-perf) are now skipped on coordinators that have no local catalog, instead of erroring.
- Kubernetes container-name lookup is now cached per pod, avoiding repeated `kubectl get pods` calls that could fail under transient API load.

## [4.0.1] - 2026-06-16

- `--namespace` is now optional for the K8s transport and defaults to `default`. Previously `ddc collect k8s standard|diagnosis` errored with "--namespace is required" when the flag was omitted.

## [4.0.0] - 2026-06-10

- Documentation accuracy fixes (README, FAQ): corrected JVM tool opt-in wording, added local/local-k8s examples to help text.

## [4.0.0-rc.6] - 2026-06-01

- Diagnosis mode now enables five log types by default that were previously off: tracker.json, vacuum log, acceleration log, access log, and hive-deprecated log. Standard mode defaults are unchanged.
- `metadata_refresh.log` is now a toggleable log type in both modes: disabled by default in standard, enabled by default in diagnosis. New `--collect-meta-refresh-log` flag on both command loops.
- New `--collect-hive-deprecated-log` flag (diagnosis-only); collection was previously wired up end-to-end but the flag and TUI option were missing.

## [4.0.0-rc.5] - 2026-05-26

### Breaking changes

* `--label-selector` has been split into two flags with single, distinct purposes:
  * `--detect-label-selector` (no short form, default `role=dremio-cluster-pod`) — identifies Dremio coordinator/executor pods for file streaming.
  * `-l, --container-log-label-selector` (default empty) — filters which pods' container logs end up in `kubernetes/container-logs/`. Empty means all pods in the namespace, restoring the v3 behavior of capturing ecosystem pods (catalog-server, opensearch, mongodb, nats, operators) that issue #335 reported missing.

  Anyone passing `--label-selector` will see cobra's unknown-flag error. Migration:
  * To scope which Dremio pods get their files streamed: `--detect-label-selector <selector>`.
  * To scope which pods' container logs are collected: `-l <selector>` (same short form as before, but new semantics).
  * For the v3-style "scope everything to one pod" behavior, pass both flags with the same value.

- Container logs are now collected from all pods in the namespace (restores v3 behavior); the `--detect-label-selector` flag continues to scope only Dremio pod file streaming.
- Fixed rocksdb-viewer collection silently skipping cluster-stats, WLM, system-tables, and queries-perf when `--dremio-rocksdb-dir` was not set; now falls back to the per-node autodetected path.

## [4.0.0-rc.4] - 2026-05-21

- Fixed TUI log-path autodetection to respect JVM last-value-wins semantics when the same `-D` flag appears multiple times in the Dremio process arguments.

## [4.0.0-rc.3] - 2026-05-18

- Reverted WLM output filenames to the v3 layout (`queues.json`, `rules.json`, `engines.json`, `cluster_usage.json`).

## [4.0.0-rc.2] - 2026-05-15

- Diagnosis mode is now gated behind a support password in the TUI. Entering `standard` mode remains open to everyone; entering `diagnosis` prompts for the password.
- Refined TUI screen labels and descriptions for clarity.

## [4.0.0-rc.1] - 2026-05-07

- TUI prompts for kubeconfig path when none is auto-detected; new --kubeconfig flag on k8s and local-k8s subcommands.
- Downgraded UPX 4.2.4 because of WSL issues.

## [4.0.0-beta2] - 2026-04-27

- Fixed queries-perf day filter to correctly scope collected files to the configured date range.
- Reduced K8s SPDY streaming overhead for faster file transfer.
- TUI always emits `--system-tables` in the generated CLI command so the list is explicit and reproducible.
- Never collect keystores, certificates, or private keys from configuration directories.
- Fixed flaky JVM flag capture test by polling for JVM process registration.

## [4.0.0-beta1] - 2026-04-16

DDC v4 is a full redesign of the Dremio Diagnostic Collector.

1. **Streaming architecture** — Files stream directly from remote nodes to the DDC host. No intermediate tarballs on pods/nodes, eliminating disk pressure and `kubectl cp` timeouts.
2. **Two collection modes** — `standard` (lightweight logs) and `diagnosis` (full JVM diagnostics). Replaces the previous five overlapping collection profiles.
3. **Three transports** — SSH, Kubernetes, and new Local mode for single-node collection without SSH/K8s overhead. A Local-K8s hybrid mode is also available.
4. **Interactive TUI overhaul** — Rebuilt with `charmbracelet/huh` forms. Node discovery and selection, live CLI command preview, and transport-specific configuration screens.
5. **No YAML configuration** — `ddc.yaml` is removed entirely. All settings are CLI flags. The TUI generates a reproducible one-liner via "Show CLI command".
6. **SPDY-based K8s executor** — Kubernetes commands use the SPDY protocol for reliable streaming execution on clusters.
7. **PAT-token-less collection** — System tables, WLM configuration, cluster stats, and queries-perf are collected directly from the coordinator node, removing the REST API and PAT token dependency for these data types.
8. **Query performance data** — Collects per-query performance metrics, split into daily files (`queries-perf.YYYY-MM-DD.json`) for easier analysis.
9. **Diagnosis tooling** — Async profiler, JFR, jstack, top, and heap dump collection with synchronized start across all nodes for consistent diagnostics.
10. **Real-time progress reporting** — Per-node status with file-level progress (name, size, percentage), thread utilization, and per-tool error reporting in the TUI status screen.

## [3.5.7] - 2026-02-20

### Changed

* Changed - Bump golang to 1.24.13

## [3.5.6] - 2026-01-05

### Added

* Added #327 - Try both http and https when connecting to localhost for Health check and WAF modes
* Added #328 - Collection throttling similar to transfer throttling

## [3.5.5] - 2025-09-29

### Fixed

* Fixes #324 - handle sidecar containers better (don't assume the Dremio container is the first one)

### Added

* Simple summary to end of ddc logs


## [3.5.4] - 2025-09-29

### Fixed

* fixed an issue where `server.json` logs were not picked up from the archive directory
* updated golang to 1.24.6 for security fixes

## [3.5.3] - 2025-07-03

### Added

* Extra logging

## [3.5.2] - 2025-07-03

### Added

* Added `--is-master` flag for local-collect job to force node to be treated as a master coordinator, skipping automatic detection. This is useful for obscure Dremio versions that don't work with normal master node detection.

### Fixed

* Fixed PAT token validation to require PAT for both health-check and WAF collection modes when running on master coordinators (previously only checked health-check mode).

## [3.5.1] - 2025-06-24

### Changed

* Changed the number of days captured by queries.json from 3 to 28 for the WAF collect mode.

## [3.5.0] - 2025-06-18

### Added

* copying now happens in chunks and not all at once, with a 30 second pause between chunks. This is to help with large tarballs and reduce the stress on the network and filesystem.
* configurable archive splitting behavior with `-z, --archive-size-limit-mb` and `--disable-archive-splitting` flags
* kubernetes cluster information collection now happens later in the process so we can see if there are any events during collection

## [3.4.1] - 2025-05-15 

### Fixed

* fixed an issue where the `ddc.log` does not get archived if the `--output-file` path is different from the current working dir

## [3.4.0] - 2025-05-12 

### Changed

* Replaced simple dremio.conf parser with proper HOCON parser implementation
* Only run REST API collection on master coordinators
* Modified PAT validation to only require PAT for health-check mode on master coordinators
* Enhanced master coordinator detection to check both JVM arguments and dremio.conf (JVM arguments take precedence)
* Simplified the TUI by removing most status indicators and executor detail. Error messages and coordinator status are more front and center
* add verification of flags in root command.

### Removed

* Removed old simple parser
* Removed `disable-rest-api` flag and related code from all commands, now automatically detects if a node is a master coordinator

## [3.3.4] - 2025-04-17

### Added

* added REST-API-only `local-collect` mode for Dremio Software installations (`"is-rest-collect": true`)
* for REST-API-only mode, added guardrail for collecting sys.jobs_recent based on cluster usage via `"rest-collect-daily-jobs-limit"`
* added `collect-hs-err-files` setting to collect any hs_err files from the log directory
* added support to include collection for `server.json` log files

### Fixed

* fixed an issue where the log directory was not being detected correctly if `queries.json` was the only log type being collected
* updated go to 1.24.2 due to several security vulnerabilities
* updated gosec and golangci-lint versions to be compatible with this version of go
* updated golang.org/x/net to v0.39.0 due to security fixes
* updated k8s.io/api to v0.32.3 due to the upgrade of golang.org/x/net

### Changed

* free space required is now dependent on collection mode, 5GB for light, 25 GB for standard and standard+jstack, 40 GB for health checks
* jobs_recent sys table is not collected as part of default ddc config
* limited sys.jobs_recent collection to 7 days maximum

## [3.3.3] - 2024-03-11

### Added

* added new parameters in ddc.yaml `system-tables` and `system-tables-cloud` to specify which system tables a user wishes to collect. The defaults remain the same as before.

## [3.3.2] - 2024-02-18

### Added

* added new --no-log-dir flag to make it easier to skip the log directory check
* updated the log directory check failure to provide potential next steps

### Changed

* increased default timeout for system table collect for health check to 1440 seconds
* increased default timeout for system table collect for light, standard and standard+jstack to 120 seconds
* jobs_recent sys table is collected last

## [3.3.1] - 2024-01-09

### Fixed

* -l selector was not being applied when kubectl was available

## [3.3.0] - 2024-01-03

### Added

* capture container logs of all pods in namespace
* cpu architecture detection for each host
* The cpu architecture specific ddc local-collect binary is sent to the node

### Fixed

* fix for CVE-2024-45338 which could cause extremely slow parsing

### Changed

* no longer have specific zookeeper directory for container logs
* made error messages more consistent

### Removed

* removed zookeeper specific code for log capture
* removed `kubernetes/dremio-master` folder

## [3.2.8] - 2024-12-18

### Added

* store some very lightweight container cpu, mem, and disk usage statistics
* store cgroup version

### Fixed

* guard against integer overflow when copying files using k8s go api
* guard against reading malformed headers when extracting tar

### Changed

* updated libraries and go version
* updated linter and security checker


## [3.2.7] - 2024-10-09

### Added

* added collection of the vacuum log
* retry client id with ssl if http fails
* have a special build for local-collect only, this shrinks binary size quite a bit

## [3.2.6] - 2024-09-20

### Changed

* easier cluster id retrieval that uses less resources
* meaning of the cluster id timeout is now for http request timeout
* transfer files from ssh copy now have a timestamp added, this should make collisions less problematic
* now retrieving the last configuration value from dremio.log.path in case someone has duplicates we will use the final one

## [3.2.5] - 2024-09-13

### Added

* autodetection of gc log name from the logging parameter, this removes the need to set gc log matching pattern
* enhanced logging during file iteration while searching for logs in the gc logging folder

## [3.2.4] - 2024-09-09

### Added

* added support for using older kubectl clients since the kubectl cp interface is stable, by checking client version we can safely check if retries are supported and only add them if the are

## [3.2.3] - 2024-09-06

### Added

* --context or -x flag to provide support for passing the kubernetes context into ddc, this works for both the
kubeAPI as well as the the kubectl based collection
* the current context is detected if none is supplied
* added the context used to the logs
* added the context used to the collection type output
* we now log the URL of the kubernetes REST api server

### Removed

* extra log showing free disk space was confusing so it has been removed

## [3.2.2] - 2024-09-03

### Changed

* added note that the executor can be empty during the UI prompts

### Added

* remove host from executor list if it is present in the coordinator list
* remove a host from the list of nodes if it has been specified twice

## [3.2.1] - 2024-08-26

### Added

* timeout for cluster_id search
* timeout for system table export
* added back -t pat prompt this fits in well with current collection strategies and passing in the pat to standard is not obvious for everyone

### Changed

* calling remote cleanup as soon as a tarball is transferred

### Removed

* removed --dremio-pat-token this flag was hidden but still in use in some cases, this was intended to be removed awhile ago use the --pat-prompt instead

### Fixed

* logger was never being reset after copy to archive, this is fixed

## [3.2.0] - 2024-08-23

### Changed

* Default for gc logs is now "server*.gc*"
* Now collecting ZooKeeper container logs from the default helm chart
* Now collects the previous container logs as well

## [3.1.2] - 2024-06-17

### Added

* added oidc auth for the k8s api

### Changed

* only run task kill on interrupt

## [3.1.1] - 2024-06-12

### Fixed

* Disabled arm64 linux musl build as it's difficult to succeed at
* warnings were not logging warnings in mode --disable-prompt but logging errors

## [3.1.0] - 2024-06-11

### Changed

* DDC will now work on older versions of Linux as we now compile with libmusl
* enhanced output of cleanup tasks in UI

### Fixed

* Windows installs without kubectl now function correctly
* Cleanup tasks were slower than they needed to be. Large speedup on large clusters.

## [3.0.3] - 2024-06-07

### Fixed

* spelling and logging fixes

## [3.0.2] - 2024-06-07

### Fixed

* security fixes
* upgrade k8s client to 0.30.1
* semantic version correction for go modules

## [3.0.1] - 2024-06-05

### Fixed

* improved logging

## [3.0.0] - 2024-06-04

### Added

* added a standard+jstack option for the --collects flag

### Changed

* removed ttop and replaced it with `LINES=100 top -H -n <iterations> -p <pid> -d <interval> -bw`
* will try and use `kubectl` for file transfers and command execution if present, but for cluster discovery and the k8s rights check the api is still used, use the `-d` flag to disable this behavior and just use the Kubernetes api directly.
* unhide most of the hidden flags so that people can use the more advanced features if they want
* in k8s pod tarball transfer now increases with node count (coordinators will have more queries.json size) the base is still 30 minutes but we add a minute for every 3 pods

### Fixed

* CTRL+C cancels all running processes and remote calls also executes any file or folder cleanup that was pending
* ignoring errors when searching for cluster ID as high usage clusters have files vanish during search
* improved timeout error messages
* improved UX when waiting on cleanup tasks to finish, CLEANUP TASKS is now a reported status

## [2.4.3] - 2024-04-25

### Changed

* removing sys.boot and sys.cache.objects from health check capture
* using sys.jobs_recent when available instead of queries.json
* sjk jar updated

## [2.4.2] - 2024-04-23

### Added

* support for retrieving GC logs by the jdk-11 compatible flags

## [2.4.1] - 2024-04-12

### Added

* more logging around transfer life cycle
* extra AWSE engine is exported by WLM process

### Changed

* timeout for transfers dropped to 30 minutes from an hour
* dropped retries from 200 to 100 for network transfer

## [2.4.0] - 2024-04-04

### Added

* we now support passing the PAT via stdin

### Changed

* when using DDC standard collection we now pass the pat to local-collect on nodes via standard in using Kubernetes and ssh. This improves security
* bumped retries up to 200 for Kubernetes and dropped the pause time between retries from 100 milliseconds to 50 milliseconds


## [2.3.0] - 2024-03-28

### Changed

* the default job profiles is now 20 for everything except the health check where it remains 25000. This default only works if
someone has added the PAT which is always available
* moved all rest API calls to the start of the process. This is to minimize the amount of operations that fails if a token expires.

## [2.3.0-rc3] - 2024-03-26

### Fixed

* was using move instead of copy for fallback strategy

## [2.3.0-rc2] - 2024-03-21

### Added

* added a --label-selector flag for the kubernetes pods which follows the standard [kubernetes approach](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors), this is entirely optional and will use the current default if nothing is specified
* show the collection arguments used for DDC

### Changed

* queries.json capture days defaults to 30 for --collect standard and --collect health-check
* retrying up to 99 times on the incremental copy of the tarballs
* change the order of configuration values visible in the UI for readability

### Fixed

* prompt UI now is not engaged if --namespace, --disable-prompt, --detect-namespace or --ssh-user is used

## [2.3.0-rc1] - 2024-03-21

### Fixed

* fixed races in retrieval of tarballs from pods
* fixed more output for batch mode

## [2.3.0-beta3] - 2024-03-21

### Added

* retry logic for copy from
* high hard-coded timeouts for copy from and copy to pod, if someone really wants this to be configurable we accept PRs

## [2.3.0-beta2] - 2024-03-20

### Fixed

* logging had extra whitespaces in it and this broke the output for the UX, cleaning this out now
* logging only individual lines instead of groups of lines together as was possible with kubernetes output, now logging output for k8s should be more logical

## [2.3.0-beta1] - 2024-03-19

### Added

* fine grained updates of job status
* fallback to local collect only when trying to collect with `--detect-namespace` and `--disable-prompt`

### Changed

* -t flag now means for job profile collection threads and all other collection is now single threaded
* disabled jstack by default
* reduced concurrency in cluster copy operation to simplify logic threading

### Fixed

* never closed the reader for kubernetes.CopyToHost
* no longer waiting on result of stream copy if it fails in kubernetes.CopyToHost should enhance stability in some networks

## [2.2.1-beta1] - 2024-03-13

### Added

* option to change the tmp limits in gb
* --disable-prompt now outputs the status and result as json

## [2.2.0] - 2024-03-07

### Added

* we now support running ddc in a kubernetes pod assuming the following rights have been giving to the pod

### Changed

* concurrent transfers are a bit more aggressive and will attempt to keep 2 transfers going at all time
* use kubernetes api instead of kubectl

### Removed

* kubectl describe node and kubectl describe pod had to be removed as they required kubectl and not available easily via the API

## [2.1.2] - 2024-02-23

### Added

* --pid flag for local-collect
* --transfer-flag for advanced users of the ddc command to override the hard coded value

## [2.1.1] - 2024-02-23

### Added

* more logging on retrieval of dremio home and log directories
* storing ps output from autodetection in diag tarball under the node-info
* log rate of reading files when searching for cluster ID

### Fixed

* error message when findClusterID failed was confusing
* sanitizing intput from autodetection of dremio home, conf and log directories

## [2.1.0] - 2024-02-15

### Added

* retries=5 added to the kubectl cp command
* limit number of transfers of tarballs to 2 at once to help with system or bandwidth limitations

## [2.0.1] - 2024-02-14

### Added

* validation for the --collect mode.

## [2.0.0] - 2024-02-13

### Fixed

* a log was leaking to the output when it should have been going to ddc.log
* logging error, jstack collection was called gc log collection
* autodetect in gclogging was not working this has been added back

### Removed

* Removed many of the command line flags as they were little used, ddc.yaml still provides all the options needed
* the -k and --k8s flags are now inferred by the use of the --namespace flag

### Added
* ddc interactive prompt when no options are passed to the command that takes you through a menu driven selection
* Added --collect with the available values of light, standard, health-check default is quick.
  * `--collect light` has no jfr, jstack, ttop and only 2 days of logs and queries.json
  * `--collect standard` is the old default (jfr, ttop, jstack, 28 days of queries.json and 7 days of logs)
  * `--collect healthcheck` is full + fires the pat prompt which adds job profile collection

### Changed

* k8s collection now no longer takes -c and -e flags, and only a full cluster capture is supported with k8s

## [1.0.1] - 2024-02-07

### Added
* include `ddc.log` in the final diag tarball

## [1.0.0] - 2024-02-01

### Changed

* reporting back failed autodetect due to permissions
* DDC now requires 40gb of space free wherever the --transfer-dir or --tarball-out-dir is specified. If this is not available the collection will fail

## [0.9.1] - 2024-01-25

### Changed

* now will validate REST api configuration sooner in the local-collect process and stop collection if it is invalid
* UI was not reporting correctly when pat was set with DDC.yaml
* have UI update after token prompt for a better UX

## [0.9.0] - 2024-01-12

### Added
* collect kubectl describe output for pods
* better error message for validation failure

### Changed
* Using presence of queries.json or server.log to validate correct logging directory
* Updated list of available system tables for Software and Cloud
* ddc command no longer uses random output directory in /tmp for copy destination, but instead uses the directory for the tarball output
* ttop no longer outputs to the temp folder
* ddc.yaml tmp-output-dir now defaults to using tarball-out-dir as it's base directory
* tmp-output-dir is now deprecated as it was too hard to configure correctly
* default --transfer-dir is now /tmp/ddc-(TIMESTAMP)
* will fail ddc if we use a --tarball-out-dir or a --transfer-dir that has any entries besides: ddc, ddc.log, ddc.yaml or nodeName.tar.gz

### Fixed
* fixed not actually allowing the DREMIO_LOG_DIR to be used

## [0.8.3] - 2023-12-21

### Fixed
* fixed summary.json missing clusterId and Dremio version

## [0.8.2] - 2023-12-19

### Added
* added more information to the TUI to make clear the collection status
* added addtional info to summary.json

## [0.8.1] - 2023-12-18

### Added
* collect kubectl describe output for nodes
* add `mount` and `lsblk` outputs into `node-info.txt` file for each node

### Fixed
* fixed jcmd command syntax when getting dremio version from process info

## [0.8.0] - 2023-12-01

### Added
* ddc.log file location on command start and on command end
* ddc falls back to logging to the temp directory if the default location is not present
* --ddc-yaml flag now for local-collect to be able to read a ddc yaml from anywhere
* added validation and logging of ddc.yaml when running the ddc command
* automatic detection of dremio log and configuration directories from the dremio process.
* an effort is made to detect the rocksdb folder
* cluster ID is captured from the rocksdb folder
* dremio version is now captured from the classpath

### Changed
* Major UX redesign: minimized the output from the tool to the essential, no more wall of text
* failing validiation of the dremio log directory
* will fail the collect if log directory only has one file or is inaccessible
* will fail the collect if conf directory is empty or inaccessible
* no longer require executor be given to the ddc command, but we still require a coordinator

### Fixed
* no longer logging we stopped an existing JFR recording when we didn't

## [0.7.4] - 2023-11-22
### Fixed

* AWSE coordinator/executor detection changed - now checks for coordinator first
* JFR now attempts a silent stop for existing DDC JFR recordings, this will clean up any collections that had not been properly stopped

## [0.7.3] - 2023-11-09
### Fixed

* now copy, archive, and delete copy instead of archive in place log files #130
* unexpected use of tmp path #123
* clean rest API URL by adding check for trailing slash #127

## [0.7.2] - 2023-10-06

### Fixed

* Check PID doesn't return 0 and fail gracefully if it does
* Fixed collections for scale out coordinator(s) for kubernetes
* Fixed issue where PAT token was not being masked in the `ddc.log`

### Changed

* Changed K8s container log collection to be multi-threaded

## [0.7.1] - 2023-09-01

### Fixed

* SSH banner was breaking file naming for scp transfers from nodes

### Changed

* hostname detection changed to use file under /proc instead of command

## [0.7.0] - 2023-08-02

### Added

* end to end testing around ssh collection

### Fixed

* fixed ttop collection on premise
* NOTICE file is now present which includes dependencies authors and their copyrights

### Changed

* removed metrics collection due to licensing issues
* removed viper configuration parsing due to licensing issues
* Invalid or missing ddc.yaml will now stop execution
* earlier exit of remote execution of ddc if copying of ddc or ddc.yaml fails

## [0.6.1] - 2023-07-17

### Added

* binary for arm64 windows

### Fixed

* Windows collection and the ability to run tests on Windows

## [0.6.0] - 2023-07-13

### Added

* flag to specify the Dremio pid
* flag to control collection of jvm flags
* flag to control os information collection
* flag to pick up ddc.yaml from a specified directory when running the remote collecting `ddc` command
* flag to disable rest api calls
* ddc awselogs - automates log collection for awse instead of requiring remote connections one can run just this one command from any node where the /var/efs/logs directory is located and get all logs for each node
* we now store the output of kubectl log from each container on all pods that are matched
* added --transfer-flag to change the output directory for ddc and tarball captures. This should allow dealing with limits in partition size to be dealt with

### Changed

* development for ddc now requires a kubernetes cluster
* when used with the main ddc command --dremio-pat-prompt one will receive a password prompt. This password will be sent to all nodes. This removes the need for adding --dremio-pat-token to the yaml
* when using `ddc local-collect --dremio-pat-token ""` the user will receive password prompt
* executors now have --disable-rest-api passed to them instead of a blank --dremio-pat-token
* we now only look for ddc.yaml before we considered a bunch of different configuration file types, this will allow us to simplify out configuration code at a later date
* with the new ability to specify where the transfer files are stored, we no longer brute force delete the transfer folder (which was /tmp/ddc and therefore very safe to delete), we now only delete ddc, ddc.yaml and the tarball that matches the host name from the remote node, this will prevent people from deleting all of their data directory for example)

### Fixed

* when --dremio-pat-token was used it would show up the argument in some logs, this has been corrected
* job profile collection was reporting collected profiles even when they errored out
* dremio-env now has the correct has the correct name of dremio-env
* parsing was silently failed when ddc.yaml had an incorrect format or syntax error, this has been resolved.

## [0.5.0] - 2023-06-21

### Added

* added "ttop" reporting for local-collect which allows reporting on the threads in java by cpu usage and gc allocation rate
* now have dremio-cloud support

### Fixed

* fixed broken thread pool that was not limiting work at all, now have test to detect this now
* windows development now functions
* added some type assertions around the handling of maps to prevent bugs

### Changed

* if table is missing from system table capture now it will just skip it, this means better handling of different versions.
* less chatty logs and we now have simplified logging of progress in ddc

## [0.4.0] - 2023-06-16

### Added

* configuration options using --rest-http-timeout for setting request timeout during rest collection
* DDC Linux is now embedded in the Windows and Mac versions of DDC, this means one less binary to move around

### Fixed

* gc logs now respect log age (default 7 days)
* windows collection was broken with ddc, this is now fixed
* executor capture was broken on ssh due to difference in argument parsing between k8s and ssh
* sudo now is respected when copying files back and forth with ssh installs

### Changed

* removed ginkgo for testing, this should make contributions easier
* logs are much less chatty in the console, they are still busy in the logs
* default ddc.yaml is much less noisy and busy
* updated code samples in cli

## [0.3.2] - 2023-06-08

### Added

* redaction of PAT token in logs
* enhanced logging of configuration file to help in identifying typos in the conf
* more tests

### Fixed

* REST api capture was disabled, this is now fixed
* job profiles were always selecting one type, now the types of job profiles are spread out
* we were always downloading the same job profile now we are not
* fixed race in cli output to non thread safe implementations
* spelling fixes
* AWSE sometimes is tricky and fools DDC which is the correct PID we have no added more thorough detection

## [0.3.1] - 2023-06-07

### Added

* support for untrusted certs when accessing the dremio API

### Fixed

* We were logging WARN messages for unsupported kinds, we are ignoring those now and there will be a debug log that explains we are not masking those kinds

### Changed

* if unable to detect any dremio PID process we will now exit with an error that states one must run sudo to run collections
* several warnings have the text error in them, this was leading to people thinking there was an error when really it is just a warning that may or may not be significant
* REST calls now only occur on the first coordinator and will not occur on subsequent nodes

## [0.3.0] - 2023-06-02

### Added

* logs now stream from the nodes capturing this give a sense of progress
* added k8s json file password masking
* password masking for dremio.conf
* prevent collection when invalid k8s or ssh is given

### Fixed

* if no gc log is set or found the gc log collection skips
* gclog detection was running on the root ddc command, this has been
  moved to a later evaluation time than the init() command
* was removing the test tmp dir by accident
* fixed a race in the cli that lead to it exiting when streaming before all data had been written out

### Changed

* jps -v is now used to parse startup flags, this works more
  consistently than ps -f
* gclog detection now will log a warn if it overrides a setting
* default gclog directory is now empty in ddc.yaml this should usually
  not need to be set
* matcher on gc logs now will match .current files
* beta enhanced AWSE detection, may still have to manually collect with local-collect in some cases

## [0.3.0-rc1] - 2023-06-01

### Fixed

* awse log directory fix
* awse pid fix
* removed stale logging in multiple packages
* removed no longer used flags for root command
* metrics fix and logger test fix
* cover and test scripts are separate so failures are not buried

### Changed

* updated docs for 0.3.0
* now log both kinds of metrics
* logger name change for warn resulted in failing tests
* tab layout for metrics report

## [0.3.0-beta5] - 2023-06-01

### Fixed

* forgot to call start on thread pool stopping all collection

### Changed

* simplified thread pool
* metrics now collect to json fixing #87 no need to have a flag for now

## [0.3.0-beta4] - 2023-05-31

### Changed

* job profiles now threads
* new improved thread pool that executes more consistently instead of in bunches
* support for more than just gzipped archive logs

### Fixed

* archiving of logs now works correctly and will grab several days of logs

## [0.3.0-beta3] - 2023-05-26

### Added
* added logging for configuration as it has been picked up

### Fixed
* jstack was not pausing long enough between iterations
* don't delete jfr after capturing it. fixes #100
* removed old $ variables fixes #102
* verbosity was broken, now works even if someone asks for more verbosity than we have
* defaults were not set for WLM, export system tables and kvm store report
* inverted check for wlm, kv store, dremio config, disk usage and job profile collections fixes #104 and #98
* command line flags are only bound to viper if they are passed
* command line flag variables are now parsed directly from viper, this allows configuration to override the flags fixed #103
* if archive folder is not available just log an error and skip it
* cli flags take precedence

## [0.3.0-beta2] - 2023-05-25

### Changed

* will no longer collect job profiles when queries.json is not present
  on a node and will log a warning when job collection is enabled.

### Fixed

* fixes https://github.com/dremio/dremio-diagnostic-collector/issues/80 now releases that are not linux contain an extra binary and example ddc.yaml file editing the file will change the parameters that run remotely on the server
* fixed  https://github.com/dremio/dremio-diagnostic-collector/issues/86 local capture metrics were not working
* old thread pool was buggy, wrote new one by hand, works well
* removed a lot of code around capture and collection as it is no longer needed
* logging to two sources, and now includes logs in the final tarball
* local-collect will archive what is had now fixed https://github.com/dremio/dremio-diagnostic-collector/issues/84
* fixes https://github.com/dremio/dremio-diagnostic-collector/issues/77 removing k8s from local-collect
* fixes https://github.com/dremio/dremio-diagnostic-collector/issues/78 consent formatting
* fixes https://github.com/dremio/dremio-diagnostic-collector/issues/79 consent was backwards now works as expected

## [0.2.3] - 2023-05-23

### Fixed
* logs duplicated under incorrect path

## [0.3.0-beta1] - 2023-05-16

### Added

- Local capture command that can run locally on a node.
- Added configuration file support ddc-capture.yaml in local folder (also supports json, toml, hcl, env, and props file formats). The configuration options are the same name as the flags. Run ddc local-capture --help for more information.

### Changed

- removed all formats except the health check format

## [0.2.2] - 2023-05-15

### Added
- support for sudo


## [0.2.1] - 2023-02-14

### Added

- Easier to use http client

### Fixed

-  Excluding files did not accept wildcards
-  Fix k8s namespace syntax. Use `-n` option instead of `namespace:label`
-  AWSE deployments can have bundle multiple dupe named files under one IP

## [0.2.0] - 2022-12-08

### Added

- Support for health check format
- Support for basic format and other future formats
- Kubernetes cluster level config collection

### Fixed
- Issues with windows path formatting

## [0.1.5] - 2022-11-10

### Added

- Support for JFR collection
- Ability to exclude files (exact match)
- Flag to specify GC log location

### Fixed

- Collected file timestamps being reset to 1970 dates

## [0.1.4] - 2022-10-26

### Added

- testing for windows environments

### Fixed

- newer version of golang ci
- moved errors to defer calls
- running ddc from windows sent the wrong path separator to pods
- running ddc from windows causes syntax issues with drive letter notation


## [0.1.3] - 2022-10-14

### Added

-  limit log collection by age #10

### Fixed

- block wildcard searches #33
- warn and continue when archiving paths that are nil (i.e. the "..data" paths you get in Dremio k8s) #34

## [0.1.2] - 2022-07-18

### Added

- dynamically find the gc.log #19
- recursively search all log and conf directories #27

### Fixed

- when archiving directory we hit an error #24

## [0.1.1] - 2022-07-18

### Added

- added dynamic container names with two new flags to use custom ones --coordinator-container and --executors-container

### Fixed

- the coordinator would never collect it's logs in kubernetes mode as the container name was incorrect

## [0.1.0] - 2022-07-18

### Added

- able to capture logs, configuration and diagnostic data from Dremio clusters deployed on Kubernetes and on-prem

[4.0.0-rc.6]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-rc.5...v4.0.0-rc.6
[4.0.0-rc.5]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-rc.4...v4.0.0-rc.5
[4.0.0-rc.4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-rc.3...v4.0.0-rc.4
[4.0.0-rc.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-rc.2...v4.0.0-rc.3
[4.0.0-rc.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-rc.1...v4.0.0-rc.2
[4.0.0-rc.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-beta2...v4.0.0-rc.1
[4.0.0-beta2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v4.0.0-beta1...v4.0.0-beta2
[4.0.0-beta1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.7...v4.0.0-beta1
[3.5.7]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.6...v3.5.7
[3.5.6]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.5...v3.5.6
[3.5.5]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.4...v3.5.5
[3.5.4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.3...v3.5.4
[3.5.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.2...v3.5.3
[3.5.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.1...v3.5.2
[3.5.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.5.0...v3.5.1
[3.5.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.4.1...v3.5.0
[3.4.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.4.0...v3.4.1
[3.4.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.3.4...v3.4.0
[3.3.4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.3.3...v3.3.4
[3.3.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.3.2...v3.3.3
[3.3.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.3.1...v3.3.2
[3.3.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.3.0...v3.3.1
[3.3.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.8...v3.3.0
[3.2.8]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.7...v3.2.8
[3.2.7]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.6...v3.2.7
[3.2.6]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.5...v3.2.6
[3.2.5]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.4...v3.2.5
[3.2.4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.3...v3.2.4
[3.2.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.2...v3.2.3
[3.2.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.1...v3.2.2
[3.2.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.2.0...v3.2.1
[3.2.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.1.2...v3.2.0
[3.1.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.1.1...v3.1.2
[3.1.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.1.0...v3.1.1
[3.1.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.0.3...v3.1.0
[3.0.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.0.2...v3.0.3
[3.0.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.4.3...v3.0.0
[2.4.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.4.2...v2.4.3
[2.4.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0-rc3...v2.3.0
[2.3.0-rc3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0-rc2...v2.3.0-rc3
[2.3.0-rc2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0-rc1...v2.3.0-rc2
[2.3.0-rc1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0-beta3...v2.3.0-rc1
[2.3.0-beta3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0-beta2...v2.3.0-beta3
[2.3.0-beta2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.3.0-beta1...v2.3.0-beta2
[2.3.0-beta1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.2.1-beta1...v2.3.0-beta1
[2.2.1-beta1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.2.0...v2.2.1-beta1
[2.2.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.1.2...v2.2.0
[2.1.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v1.0.1...v2.0.0
[1.0.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.9.1...v1.0.0
[0.9.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.8.3...v0.9.0
[0.8.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.8.2...v0.8.3
[0.8.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.7.4...v0.8.0
[0.7.4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.6.2...v0.7.0
[0.6.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.2...v0.4.0
[0.3.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0-rc1...v0.3.0
[0.3.0-rc1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0-beta5...v0.3.0-rc1
[0.3.0-beta5]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0-beta4...v0.3.0-beta5
[0.3.0-beta4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0-beta3...v0.3.0-beta4
[0.3.0-beta3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0-beta2...v0.3.0-beta3
[0.3.0-beta2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.3.0-beta1...v0.3.0-beta2
[0.3.0-beta1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.2.2...v0.3.0-beta1
[0.2.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.1.5...v0.2.0
[0.1.5]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/dremio/dremio-diagnostic-collector/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/dremio/dremio-diagnostic-collector/releases/tag/v0.1.0
