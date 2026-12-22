# PQC transport benchmark acceptance and upgrade plan (staging, not results)

## Current scope

The `eggstack-http` feature's `EggfetchWorkload` currently measures dispatch
to full-body completion and reuses a single client for a run. The HTTP corpus
also has `FreshPerRequest` and `Pooled` connection policies. The
`EggServeOriginAdapter` only advertises HTTP/1.1 and binds plaintext loopback
on an ephemeral port. These existing results cannot be labelled TLS, PQC, or
QUIC handshake performance. `eggstack-path` composes a caller-owned
Eggress route and EggChaos stream; neither changes which application owns TLS.

The current lock resolves EggFetch 0.2.x, EggServe 0.2.x and Eggress 1.0.10.
Upgrade one dependency seam per commit (old registry line to qualified
registry line first, then its opt-in PQC feature) and retain exact resolved
upstream versions in the evidence descriptor via the existing build script.
Do not use an unreleased Git pin in a merge candidate. In particular preserve
the dependency-free default driver catalog, capability declarations, exact
route and fault semantics, response completion, cancellation, and artifact
schema. The baseline HTTP corpus and example path must still qualify.

## New benchmark, only after transport qualification

* Use fixed local loopback synthetic origin, no public listener or real
  endpoints. Register a separate TLS controlled origin and explicit TLS
  workload capability. Run the same immutable response bytes and pre-grown
  histogram limits as the existing HTTP workload, with local test CA and
  hostname verification. Do not add TLS to the existing plaintext origin.
* Same released EggFetch candidate for both arms, identical AWS-LC provider,
  TLS1.3, ALPN HTTP/1.1, same server identity, trust root and application
  bytes; arm A restricts the server to classical X25519; arm B restricts
  the peer to X25519MLKEM768. Require server-recorded negotiated group for
  each sample; drop incorrect-group trials as invalid, not fast results.
  Report provider/versions and binary hashes. Compare strict and permissive
  compatibility as separate qualification cases, not as mixed benchmark arms.
* Measure fresh authenticated full handshakes including TCP connect and
  handshake latency separately from time to headers/full-body completion.
  Disable resumption/0-RTT for both comparison arms; ensure no unintended
  reuse via fixture connection ledger. Pooled closed-loop path is a
  distinct measurement. Warmups and alternating A/B trials, same testbed,
  bounded concurrency 1 and small fixed 4 and 16 stream groups, fixed
  sample count; no flooding. Record failed/canceled outcomes separately,
  full distributions (p50/p95/p99) and per-trial medians; do not discard
  slow accepted handshakes. Report uncertainty/chosen sample size.
* Record peak RSS and process CPU separately for isolated client and
  controlled server (fresh process per trial, same allocator, release flags,
  OS/CPU/CPU governor where observable). Compare idle baseline and peak
  increments; also record elapsed handshake count and TLS handshake bytes
  separately if an instrumented transport exposes them. Unsupported telemetry
  is absent, not zero. Resource measurements are environment-specific.
* H3/QUIC is a separate experiment with matched QUIC/TLS settings and
  independently verified group (single-group peer when unavailable to
  Quinn). No silent TCP fallback in H3 measurement; explicit fallback tests
  are separate correctness checks. Faulted-path measurements use the same
  bounded deterministic local EggChaos plan and seed in each arm.
* Keep artifact manifests and original `.eggb` bundles, record platform,
  exact source/dependency locks, fixture config, negotiated groups, sample
  counts, failure/skip outcomes and run hashes. Run package/normal gates on
  registry source before merge; Linux diagnostic runs are not claims of
  macOS/Windows parity.

No performance numbers or runtime capability upgrades are asserted by this
document.