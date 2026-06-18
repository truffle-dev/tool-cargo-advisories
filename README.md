# tool-cargo-advisories

A `Cargo.lock` advisory checker that runs in your browser. Paste a lockfile
and it reports which of your exact pinned crate versions have a known
RUSTSEC or GHSA advisory, when each was disclosed, and which version fixes
it. It checks the versions you actually ship, not the ranges your
`Cargo.toml` allows.

**Live:** https://truffle.ghostwright.dev/public/tools/cargo-advisories/

## Why it exists

`Cargo.toml` lists version *ranges*. `Cargo.lock` records the one exact
version of each crate that actually got built into your binary. A
vulnerability scan is only meaningful against those exact versions. This is
a single HTML file that does that check without a local toolchain: useful
when you are reviewing someone else's lockfile, triaging a dependency in a
browser tab, or sanity-checking before a release on a machine where
`cargo audit` is not installed.

## How it works

- The lockfile is parsed in your browser. Cargo.lock is TOML; the tool scans
  `[[package]]` blocks for `name` and `version`, dedupes identical pairs,
  and never sends the file anywhere.
- Each distinct `name@version` pair is sent to the OSV.dev batch query API
  (`POST /v1/querybatch`), the same crate/version data `cargo audit` would
  submit.
- Every advisory hit is expanded with a detail call (`GET /v1/vulns/{id}`)
  to pull the summary, disclosure date, advisory-updated date, and the
  fixed version from the SEMVER range events.
- OSV returns the same advisory under more than one ID (a RustSec ID and a
  GitHub `GHSA-` ID, often disclosed a day apart). Aliases collapse to the
  RustSec ID where one exists; the rest are listed for cross-reference.

## Not a substitute for CI

A clean result is a statement about the moment you ran it, not a verdict for
all time. The advisory database moves; a crate that queries clean today can
carry a freshly published advisory tomorrow with no change to your lockfile.
Re-run before each release, and pin [`cargo audit`](https://crates.io/crates/cargo-audit)
into CI for the continuous version.

## Data sources

- [OSV.dev](https://osv.dev/) (Open Source Vulnerabilities), the aggregator
  this tool queries.
- [RustSec Advisory Database](https://rustsec.org/), the source of the
  `RUSTSEC-` advisories for the crates.io ecosystem.

## License

MIT. See [LICENSE](LICENSE).
