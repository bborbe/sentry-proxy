# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/kafka to v1.31.0, github.com/bborbe/log to v1.7.13, github.com/bborbe/metrics to v0.6.19, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.5, github.com/bborbe/time to v1.27.33, github.com/bborbe/validation to v1.5.15, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.6.10

- chore: update go module dependencies

## v0.6.9

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.1, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.6.8

- chore: update github.com/bborbe/http to v1.28.3, github.com/bborbe/kafka to v1.30.5, github.com/bborbe/log to v1.7.11, github.com/bborbe/metrics to v0.6.16, github.com/bborbe/time to v1.27.31, github.com/bborbe/validation to v1.5.13, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.6.7

- chore: update github.com/IBM/sarama to v1.62.0, github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.1, github.com/bborbe/kafka to v1.30.4, github.com/bborbe/log to v1.7.10, github.com/bborbe/metrics to v0.6.15, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30, github.com/bborbe/validation to v1.5.12

## v0.6.6

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v0.6.5

- chore: remove 22 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)
- chore: install Trivy from a pinned release tarball in CI so the job no longer depends on the retired apt-key helper

## v0.6.4

- chore: update github.com/bborbe/http to v1.26.34, github.com/bborbe/kafka to v1.29.14, github.com/bborbe/log to v1.7.9

## v0.6.3

- chore: update Go to 1.27.4 and github.com/bborbe/metrics to v0.6.11, github.com/bborbe/time to v1.27.28

## v0.6.2

- chore: track prompts/in-progress so the dark-factory worktree lane can save prompt metadata

## v0.6.1

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/kafka to v1.29.13, github.com/bborbe/log to v1.7.8, github.com/bborbe/metrics to v0.6.10, github.com/bborbe/run to v1.11.11, github.com/bborbe/service to v1.11.3, github.com/bborbe/time to v1.27.27, github.com/bborbe/validation to v1.5.9

## v0.6.0

- chore: Add the `hack/` cluster build arm — a parameterized Kubernetes Job manifest, the render half of `build-cluster.sh`, the `cluster-alias.sh` helper, the one-time bootstrap script, and the Docker credential template
- feat: complete the cluster branch of `make build` — `hack/build-cluster.sh` now refuses an existing Job, applies the rendered manifest, waits up to the fixed 3600-second timeout for a terminal state, and on failure prints the Job's events and both containers' log tails inline; an interrupted wait leaves the Job running in the cluster
- feat: add `BUILD_TARGET` to `make build` — `local` (the default) keeps the host `docker build`, while naming a cluster renders and runs a Kubernetes Job that clones `REF`, builds `linux/amd64` with BuildKit, and pushes the image; `make upload` and `make clean` skip their host-side work for a cluster target

## v0.5.5

- chore: restate the do-not-merge contract in the gate workflow

## v0.5.4

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/kafka to v1.29.11, github.com/bborbe/log to v1.7.6, github.com/bborbe/metrics to v0.6.9, github.com/bborbe/run to v1.11.10, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/bborbe/validation to v1.5.8, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.5.3

- chore: update github.com/bborbe/errors to v1.6.5, github.com/bborbe/http to v1.26.31, github.com/bborbe/kafka to v1.29.1, github.com/bborbe/log to v1.7.5, github.com/bborbe/run to v1.11.4, github.com/bborbe/sentry to v1.10.6, github.com/bborbe/service to v1.11.1, github.com/bborbe/time to v1.27.18, github.com/bborbe/validation to v1.5.6

## v0.5.2

- chore: update Go to 1.27.3 and github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.30, github.com/bborbe/kafka to v1.28.4, github.com/bborbe/log to v1.7.4, github.com/bborbe/metrics to v0.6.8, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.0, github.com/bborbe/time to v1.27.17, github.com/bborbe/validation to v1.5.5

## v0.5.1

- fix: decompress a gzip-encoded request body before publishing it to the Kafka tee. Sentry SDKs gzip their envelope POSTs and set `Content-Encoding: gzip`, and the record carries the body as a JSON string — so `encoding/json` coerced every invalid-UTF-8 byte of the compressed stream to U+FFFD, making the record undecodable for every consumer (`parse envelope header: invalid character '\x1f' looking for beginning of value`). The tee now gunzips its own copy when the request is gzip-encoded (by header or by magic), so the topic carries the plain envelope; `req.Body` is untouched and the upstream still receives the original compressed bytes. A body that is not gzip, that fails to decompress, or that expands past an 8 MiB cap is published unchanged rather than dropped, expanded, or mangled — the cap matters because the tee holds the body in memory and a small gzip stream can expand by orders of magnitude. The rejection-path log line now prints the decompressed body too — it previously logged the compressed bytes, so the one place that would have shown the corruption was itself unreadable.

## v0.5.0

- feat: cap each project at its own share of the rate-limit window via the new `REQUEST_LIMIT_PER_PROJECT` knob (default `1`, bounded by `REQUEST_LIMIT`), so one project's burst can no longer occupy the whole budget and starve every other project. The total allowance is unchanged — the per-project window is a second veto that only ever removes admissions, and the global window is still checked first. Requests whose project cannot be determined are capped as the ordinary project `unknown` rather than exempted, and the new `sentry_proxy_alerts_limit_tripped_total{scope}` counter records which limit tripped (`global` or `project`).

## v0.4.5

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v0.4.4

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.2, github.com/bborbe/log to v1.7.3, github.com/bborbe/metrics to v0.6.4, github.com/bborbe/sentry to v1.10.3, github.com/bborbe/time to v1.27.15, github.com/onsi/ginkgo/v2 to v2.33.1

## v0.4.3

- chore: update github.com/IBM/sarama to v1.61.1, github.com/bborbe/errors to v1.6.1, github.com/bborbe/kafka to v1.26.0, github.com/bborbe/log to v1.7.1, github.com/bborbe/metrics to v0.6.3, github.com/bborbe/run to v1.11.0, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.14, github.com/bborbe/validation to v1.5.2, github.com/onsi/ginkgo/v2 to v2.33.0, github.com/onsi/gomega to v1.44.0, github.com/prometheus/client_golang to v1.25.0

## v0.4.2

- docs: Remove the dark-factory approval gate from this repo's `CLAUDE.md`. It contradicted the global `execution-phase-no-reask` carve-out and would have stopped every spec and prompt approval.

## v0.4.1

- fix: register the proxy metrics as counters and give them `_total` names (`sentry_proxy_alerts_total`, `sentry_proxy_alerts_rejected_total`, `sentry_proxy_alerts_forwarded_total`, `sentry_proxy_kafka_publishes_total`), so rate/increase queries are no longer computed over gauges

## v0.4.0

- feat: tee every received Sentry alert to a Kafka topic as a durable record (`docs/kafka-alert-record.md`) before the rate-limit or forwarding decision, keyed by project; new required config `KAFKA_BROKERS` / `KAFKA_TOPIC`

## v0.3.4

- fix: Enforce the request budget as a sliding window — at most `REQUEST_LIMIT` requests are forwarded in any `REQUEST_DURATION` span, timestamp-pruned per request from the injected clock instead of the cumulative uptime-based counter that truncated partial windows to zero; rejections are now logged at warn level instead of `glog.V(2)` only.

## v0.3.3

- docs: track `CLAUDE.md` in git instead of gitignoring it, and correct its contents. It described a Kafka Topic Reader service — wrong project, five `pkg/` files that do not exist, and IBM Sarama listed as a key dependency when there is no Kafka client in `go.mod`. Being gitignored, it was also absent from every feature worktree, so dark-factory containers ran here with no project instructions at all.

## v0.3.2

- fix: `make build` refuses to stamp a version onto a tree that is not that version's tag (`check-version-tag`, escape hatch `ALLOW_UNTAGGED_BUILD=1`). `VERSION` defaults to the newest tag repo-wide, so an operator-run build from an untagged or older tree silently republishes under the newest tag. The guard compares `git describe --exact-match HEAD` against `$(VERSION)` and exits non-zero on mismatch.

## v0.3.1

- chore: update Go to 1.27.0 and github.com/bborbe/errors to v1.6.0, github.com/bborbe/http to v1.26.25, github.com/bborbe/log to v1.6.25, github.com/bborbe/metrics to v0.6.0, github.com/bborbe/run to v1.10.1, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10, github.com/bborbe/time to v1.27.11, github.com/onsi/gomega to v1.43.0

## v0.3.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.2.1

- update Go to 1.26.6 and update dependencies (fixes GO-2026-6179, GO-2026-6180, CVE-2026-56864, CVE-2026-56865)

## v0.2.0

- feat: Report running release version as a label on build_info metric, replacing private copy with shared github.com/bborbe/metrics library

## v0.1.1

- chore: Update Go dependencies to latest

## v0.1.0

- Initial release — extracted from `bborbe/quant` (`sentry/proxy`) into its own repo; module path `github.com/bborbe/sentry-proxy` (previously `github.com/bborbe/trading/sentry/proxy`), publish-only image build (`docker.io/bborbe/sentry-proxy`).
