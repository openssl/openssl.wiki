# Triggering CI on a pull request

The `/ci` comment command runs the nightly and other workflows that do not run
automatically on each pull request. `/ci` is available to members of the openssl/committers team.

## Usage

Comment on the pull request with `/ci`:

| Command               | Effect                                                                     |
| --------------------- | -------------------------------------------------------------------------- |
| `/ci <job> [<job> …]` | Run the named jobs.                                                        |
| `/ci all`             | Run every job available for this pull request.                             |
| `/ci`                 | Reply with the list of jobs available on this pull request (runs nothing). |

Notes:

- `/ci` must start the comment; it is not recognised in the middle of a
  sentence.
- Job names are separated by spaces. Duplicates are collapsed and the requested
  order is kept.

### Discovering the available jobs

Comment `/ci` on its own (or with a name that isn't recognised). The bot replies
with the exact set of jobs allowed on that pull request's base branch. This is
always the authoritative, current list — the list below is a convenience.

## Available jobs

- `ct-validation-daily`
- `run-checker-daily`
- `valgrind-daily`
- `compiler-zoo`
- `run-checker-merge`
- `avx512-sde`
- `os-zoo`
- `aarch64-more-cross-compiles`
- `riscv-more-cross-compiles`
- `oss-fuzz`
- `interop-tests`

Which jobs are available depends on the pull request's **base branch**.
Currently, pull requests targeting `master` can run the full set above; pull
requests targeting a release branch get a reply saying dispatched CI is not yet
enabled there — release-branch coverage is being rolled out.

## Examples

```
/ci run-checker-daily
```

```
/ci run-checker-daily valgrind-daily interop-tests
```

```
/ci all
```

## Good to know

- **Where results appear.** Each job you request shows up as a check-run in the
  pull request's **Checks** tab, with a link to the corresponding Actions run.
- **Results are informational.** These check-runs never block merging. They are
  extra signal for reviewers, not a required status.
- **`/ci` always re-runs.** Unlike the automatic run (below), `/ci` is a
  deliberate command: it re-runs a job that already completed and supersedes one
  still in progress. Each `/ci` comment starts fresh runs.
- **Closed and merged pull requests are ignored.** The head is not moving, so
  `/ci` does nothing there.
- **CI also runs automatically on approval.** The same set of jobs is dispatched
  automatically once a pull request has two committer approvals, against the
  reviewed commit. Use `/ci` to run this coverage earlier, or to run it again.
