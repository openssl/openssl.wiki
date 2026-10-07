The `/perf` comment command benchmarks a pull request on the OpenSSL performance
lab and posts the comparison back on the pull request. `/perf` is available to
members of the [openssl/committers](https://github.com/orgs/openssl/teams/committers) team.

The lab is a small, shared set of dedicated machines that also runs the nightly
benchmarks behind [graph.openssl.org](https://graph.openssl.org). It runs one job
at a time, so use `/perf` when a change plausibly affects performance, not on
every pull request.

## Usage

Comment on the pull request with `/perf`:

| Command                          | Effect                                                                                  |
| -------------------------------- | --------------------------------------------------------------------------------------- |
| `/perf`                          | Run the default set of 10 benchmarks at 1, 8 and 32 threads, 10 interleaved repeats.    |
| `/perf <benchmark>, <benchmark>` | Run only the named benchmarks, same thread counts and repeats.                          |
| `/perf all`                      | Run every benchmark at every thread count once. Takes about an hour.                    |
| `… runs=N`                       | Set the repeat count, 1 to 20 (default 10). Ignored by `/perf all`, which always runs once. |
| `… vs=master`                    | On a feature-branch pull request, compare with `master` instead of the feature branch. No effect on a pull request against `master`. |

Notes:

- `/perf` must start the comment; it is not recognised in the middle of a
  sentence.
- Benchmark names contain spaces, so several names are separated by **commas**,
  not spaces: `/perf handshake, pkeyread rsa pem`. Case and extra spacing do not
  matter.
- Fewer than 5 repeats is a smoke test: the report will not call anything a
  regression or an improvement (see below). Use `runs=1` to check that a change
  builds and runs on every platform in a few minutes, and the default for a
  verdict.
- Pull requests against `master` and against `feature/*` branches are accepted.
  A `/perf` on a release-branch pull request gets a reply saying so.
- A pull request is compared with the current tip of the branch it targets:
  `master`, or the feature branch for a `feature/*` pull request. Add
  `vs=master` to compare a feature-branch pull request with `master` instead.
  See [Feature branches](#feature-branches) below for what each means for the
  numbers.

### Discovering the available benchmarks

Comment `/perf` with a name that is not recognised. The bot replies with the
full, current list of benchmark names. The default set is:

- `evp_fetch`
- `evp_cipher evp_isolated aes-256-cbc`
- `evp_hash evp_isolated sha256`
- `pkeyread rsa pem`
- `sslnew`
- `rsasign`
- `x509storeissuer`
- `handshake`
- `handshake ossl_lib_ctx per thread`
- `writeread tls`

The full catalogue is the one the nightly runs use, currently 55 benchmarks
from [openssl/perftools](https://github.com/openssl/perftools).

## Examples

```
/perf
```

```
/perf handshake, sslnew, writeread tls
```

```
/perf evp_fetch runs=1
```

```
/perf all
```

```
/perf vs=master
```

## What happens

1. The bot reacts to your comment and creates a **perf-lab** check-run on the
   pull request's head commit, first *Queued for the perf lab*, then *Running
   on the perf lab* once the machines are free.
2. The lab builds two things on every platform: the current tip of the branch
   your pull request is compared with (its target branch, or `master` with
   `vs=master`) and your pull request's head commit. Both are built and
   measured in the same session; nothing is precomputed. It then runs the
   selected benchmarks,
   alternating between the two builds on every repeat, so that drift on the
   machine during the run affects both sides equally.
3. When the run finishes, the check-run completes and the same report is posted
   as a comment on the pull request.

Typical durations once the lab is free:

| Request                          | Duration        |
| -------------------------------- | --------------- |
| `/perf evp_fetch runs=1`         | about 5 minutes |
| `/perf` (default set, 10 repeats) | about 1 hour   |
| `/perf all`                      | about 1 hour    |

The lab runs one job at a time and the nightly benchmark run has priority. New
checks are not started between 22:30 and 04:30 UTC, so a check requested in the
evening may not start until the morning. Your check-run stays *Queued* while it
waits; nothing is lost.

## Reading the report

Every value is a **cost per operation**, so **lower is better**. A positive
delta means the pull request is slower than the branch it is compared with,
named on the report's **base** line.

Each row is one `(platform, benchmark, threads)` tuple and shows:

- **master** and **head**: the median over the repeats for each build. The
  column labelled *master* is the baseline build, whichever branch that is.
  From 3 repeats up, `±` is the spread of that arm (median absolute deviation
  as a share of the median). Below that the cell shows `n=1` or `n=2` instead.
- **delta**: head relative to the baseline, from the paired repeats.
- **nightly range**: the lowest and highest values the baseline branch produced
  for this tuple in the nightly runs of the last 14 days. This is what "normal"
  looks like for that benchmark on that machine. Nightly runs exist for
  `master` and the release branches only, so a feature-branch baseline shows
  *n/a* here (see below).
- **verdict**: one of *regression*, *improvement*, *no change* or
  *inconclusive*, explained below. 🔴 marks a regression and 🟢 an improvement;
  🟡 marks either one flagged *low confidence*, which never fails the check.
  *no change (within run spread ±N%)* means the delta was larger than 2% but
  within twice the run's own spread for that row: the run was too noisy to
  tell, which is not the same as nothing having moved.

The report opens with the two commits that were compared, the mode and repeat
count, and how far the pull request's merge base is behind the branch it
targets. A pull request many days behind that branch does not carry what landed
there since, so those changes show up in the comparison as if they were the
pull request's; rebase for a cleaner comparison.

The check-run concludes **failure** if any row is a regression that is not
marked low confidence, **neutral** if anything is inconclusive and nothing is a
confident regression, and **success** otherwise. Like `/ci`, this is
informational and never blocks merging.

### Feature branches

A pull request against a `feature/*` branch is compared with the current tip of
that feature branch, so the deltas show the pull request's own change. Two
things differ from a pull request against `master`:

- **No nightly range.** Feature branches have no nightly runs, so every row is
  judged on the same-session comparison and the run's own spread alone, and is
  marked *no nightly baseline*. The layout-sensitive and low-confidence rules
  below still apply: how much a benchmark swings between builds, and how noisy
  it is, are properties of the benchmark and the machine, so they are taken from
  `master`'s nightly results. The report says so in a note under the summary.
- **Staleness against the feature branch.** The merge-base line and the rebase
  warning refer to the feature branch: what landed there since your pull request
  was branched or last rebased shows up as if it were your change.

`/perf vs=master` compares the same pull request head with the current `master`
tip instead, which shows what the feature branch as a whole costs. Those deltas
include everything the feature branch has changed since it forked from
`master`, and everything `master` has gained since that the feature branch does
not have, so they mean most right after the feature branch has been rebased on
`master`. The report says so in a note under the summary.

## Why a row is inconclusive

Benchmarks are noisy in ways that are easy to misread, so the report is
deliberately conservative. A row becomes *inconclusive* or *no change* rather
than *regression* in these cases:

- **Too few repeats.** With fewer than 5 repeats per build there is no spread to
  judge a difference against. Anything that moved is reported as *inconclusive
  (too few repeats)*. Re-run with the default repeat count for a verdict.
- **Head is within the nightly range.** A regression requires the pull request's
  build to be slower than *every* nightly `master` result of the last two weeks
  by a clear margin (a few percent), and an improvement faster than every one by
  the same margin. If the head value sits inside that range, or just past its
  edge, the row is *no change (within nightly range)* however large the delta
  looks. Large deltas here usually mean the `master` build in this run came out
  unusually fast or slow, not that the pull request changed anything.
- **Layout-sensitive benchmarks.** Some benchmarks, notably `evp_fetch`,
  `providerdoall`, `evp_setpeer` and `newrawkey`, can step by 10 to 30 percent
  between two builds of identical code, because performance depends on where
  the compiler happens to place a few hot objects. A delta no bigger than that
  family's own nightly swing is *inconclusive (family steps up to N%)*.
- **Known noisy tuples.** Tuples that the nightly alerting already treats as too
  noisy to judge, typically shared-context variants at 16 threads and above and
  some Windows high-thread cases, are marked *low confidence*. So is any run
  with more threads than the machine has hardware threads, such as 16 or 32
  threads on the Mac minis, where the numbers reflect the scheduler more than
  the code. A regression there does not fail the check.
- **Direction disagrees.** The same-session delta points one way while the
  nightly range says the head is on the other side of normal. Neither reading
  wins.
- **One arm missing.** A build or benchmark failed on that platform for one of
  the two builds, so there is nothing to compare.

A pull request that touches one platform can still show movement elsewhere in
the *inconclusive* section. That is the noise floor of the lab being reported
honestly, not a finding.

## Good to know

- **Where results appear.** The **perf-lab** check-run in the pull request's
  **Checks** tab, and a comment with the full report. The lab itself is on the
  OpenSSL private network, so there is no public log to follow; the report is
  written to stand on its own.
- **One check per commit at a time.** A second `/perf` while one is queued or
  running on the same head commit gets a reply pointing at the existing check.
  Once it completes you can request another, and a new push is a new commit.
- **Closed and merged pull requests are ignored.**
- **Results are informational.** The check-run never blocks merging. It is extra
  signal for reviewers, best used for changes to hot paths, locking, memory
  management or platform-specific code.
- **Baselines are fresh.** Each run builds and measures the current tip of the
  branch your pull request is compared with alongside your commit, on the same
  machines, in the same hour. The nightly range is a second reference, not the
  baseline.
