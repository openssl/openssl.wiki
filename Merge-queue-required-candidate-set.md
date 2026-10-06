This page lists the CI jobs a change must pass before the merge queue lands it on `master`, why that list is what it is, and how to change it. It is the committer-facing half of [Define the required candidate set](https://github.com/openssl/project/issues/2070), part of the [merge queue epic](https://github.com/openssl/project/issues/2069); the design is in the [merge queue proposal](https://github.com/openssl/project/blob/main/proposals/merge-queue.md#required-candidate-tests).

## What a candidate is

When a PR is ready, the queue rebases it onto the current `master` and pushes the result as `queue/pr-N`. That commit is the **candidate**: the exact code that would land. CI runs on it, not on the PR head, and the branch moves only if every job in the required set passes.

## The list

The required set is the union of two groups, minus the long jobs below.

**Workflows that run on every push** (they fire on `queue/*` branches like on any branch):

| Workflow | Jobs | Skipped when the change is documentation only |
|---|---:|---|
| [ci.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/ci.yml) | 28 | yes |
| [ci-doc-changes.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/ci-doc-changes.yml) | 3 | no |
| [windows.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/windows.yml) | 12 | yes |
| [windows_comp.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/windows_comp.yml) | 2 | runs only when a `.c` file changed |
| [run-checker-ci.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/run-checker-ci.yml) | 23 | yes |
| [run-checker-merge.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/run-checker-merge.yml) | 20 | no |
| [cross-compiles.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/cross-compiles.yml) | 25 | yes |
| [compiler-zoo.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/compiler-zoo.yml) | 19 | no |
| [fuzz-checker.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/fuzz-checker.yml) | 3 | no |
| [perl-minimal-checker.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/perl-minimal-checker.yml) | 1 | yes |

**Workflows the bot dispatches against the candidate** (today it dispatches them against the PR head at two approvals):

| Workflow | Jobs |
|---|---:|
| [run-checker-daily.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/run-checker-daily.yml) | 121 |
| [os-zoo.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/os-zoo.yml) | 28 |
| [riscv-more-cross-compiles.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/riscv-more-cross-compiles.yml) | 13 |
| [aarch64-more-cross-compiles.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/aarch64-more-cross-compiles.yml) | 5 |
| [ct-validation-daily.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/ct-validation-daily.yml) | 5 |
| [interop-tests.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/interop-tests.yml) | 4 |
| [avx512-sde.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/avx512-sde.yml) | 3 |
| [valgrind-daily.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/valgrind-daily.yml) | 2 |
| [oss-fuzz.yml](https://github.com/openssl/openssl/blob/master/.github/workflows/oss-fuzz.yml) | 2 |

`compiler-zoo.yml` and `run-checker-merge.yml` are in both groups and count once. The `validate-dispatch-inputs` guard job is not a test and is not required.

## Jobs over 30 minutes are not required

A candidate takes as long as its slowest required job, and the queue lands PRs one at a time per branch, so the longest job sets how many PRs can land in a day. The cut is at 30 minutes because the Windows jobs take 25 to 27 and have caught real regressions on their own. Measured on `master` between 2026-05-01 and 2026-10-02 (median of successful runs):

| Job | Minutes |
|---|---:|
| valgrind-daily.yml `check-valgrind-suppressions` | 78 |
| cross-compiles.yml `cross-compilation (hppa-static)` | 54 |
| oss-fuzz.yml `Fuzzing` | 50 |
| cross-compiles.yml `cross-compilation (m68k-static)` | 43 |
| interop-tests.yml `test (gnutls)` | 41 |
| os-zoo.yml `linux-riscv64` | 37 |
| compiler-zoo.yml `vs2013 (x86, …)` | 35 |
| cross-compiles.yml `cross-compilation (sh4)` | 34 |
| run-checker-daily.yml `memory_sanitizer_slh_dsa` | 32 |
| cross-compiles.yml `cross-compilation (armel)` | 31 |
| compiler-zoo.yml `vs2013 (amd64, …)` | 26 (excluded with its x86 twin) |

The `cross-compilation (<label>)` names use the per-entry labels introduced in
[openssl/openssl#33121](https://github.com/openssl/openssl/pull/33121); until it is merged
those jobs show their full matrix values instead.

These jobs keep running where they run today, on `master` after the merge and in the nightlies. They are not run on candidates once landing starts. Until then nothing changes.

## Documentation-only changes

Five push workflows have `paths-ignore` for `doc/**`, `*.md`, `*.pod`, `README*`, `funding.json`, `LICENSE.txt` and `VERSION.dat`. A candidate that touches only those paths produces no run for them, and the queue expects none; the required set for such a candidate is the remaining workflows. `windows_comp.yml` is the mirror case: it runs, and is expected, only when a `.c` file changed.

## How the list is used, by phase

- **Phase 0 (now)**: the list is written down on this page, and a machine-readable draft is attached to [openssl/project#2070](https://github.com/openssl/project/issues/2070). Nothing is removed from any workflow.
- **Phase 1, shadow**: the queue builds candidates but lands nothing. Candidates run the full list, long jobs included, and the bot's advisory check on the PR shows two verdicts: against the required set and against everything. This is how the cut is checked against real candidates.
- **Phase 3, landing**: the long jobs stop running on `queue/*` branches, the required set becomes binding, and the bot judges a candidate by it alone.

## Changing the list

Until the queue judges candidates, nothing reads this list, and changing a workflow needs
no change here beyond keeping this page accurate.

Once it does, the bot compares each candidate's jobs with the list by name. Where the bot
reads the list from, a file next to the workflows or the workflow files themselves, is
decided in [openssl/project#2081](https://github.com/openssl/project/issues/2081). Either
way, renaming or removing a required job then has to update the list in the same change,
otherwise the bot reports the job as missing and every candidate fails. Adding a job over
30 minutes needs nothing: it is simply not required.

Job names are what the GitHub Jobs API reports. GitHub truncates them to 100 characters,
so a matrix job needs an explicit `name:` built from a short per-entry label, as in
`interop-tests.yml` or `cross-compiles.yml`, rather than the default that concatenates
every matrix value.
