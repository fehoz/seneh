# seneh

The seneh CLI is a standalone validator for Git merge statistics, needing zero third-party libraries and capping results at 6192 unless changed.

## What it does

Here you will find seneh, a Python helper with no outside packages that brings predictability to merge statistics for Git repos.

seneh: small Git utility for merge statistics (Python)

- [Questions people ask](./FAQ.md): answers about merge statistics

Give it a path, skim the brief summary, and act on the return code in your scripts.

## Motivation

This exists since the primary branch may be called main, master or something else. Another pitfall: a tag is either lightweight or annotated, and each carries different metadata.

## Setup

```sh
pip install git+https://github.com/fehoz/seneh
```
No runtime packages; tried on Python 3.10+.

## Running the command

```sh
python -m seneh input.git
```
As a library:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```
The process returns 0 if all refs are fine, 1 if anything deserves a look, and 2 when the input is invalid.

## Switches

| Switch | Behaviour |
|---|---|
| `--max N` | process no more than N refs |
| `--report json` | emit each result as its own JSON line |
| `--quiet` | stay silent and just return the code |
| `--fix` | save a repaired version alongside the original |

## Tricky situations covered

- A slash is legal in a branch name, making it resemble a path.
- After rebasing, the committer timestamp no longer matches the author timestamp.
- A remote may still hold branches that were already merged.

## Questions and answers

**Should I pick a larger package instead?**
Do so if it is in your project already. This one targets scripts and build jobs, where reviewing one file is simpler.

**How does it cope with huge inputs?**
Where the format permits, refs are streamed, keeping memory use fairly level.

**Are my Git repos altered?**
Just when you pass `--fix`, and even then the result goes to a separate file, leaving the original as it was.


## Trade-offs

Not every broken ref gets fixed; anything it cannot process is reported.

## Sending changes

Compact patches that include a test are appreciated.

## Git pitfalls in brief

The primary branch may be called main, master or something else. A tag is either lightweight or annotated, with its own metadata. A slash is legal in a branch name, making it resemble a path. Rebasing makes committer and author timestamps diverge. A remote may still hold merged branches. A shallow clone lacks the history that checks on age rely upon.

## Sample findings

```
seneh: ref 1: warn - default branch names vary between main, master and others
seneh: ref 2: warn - tags can be lightweight or annotated, with different metadat
seneh: ref 3: ok - branch names can contain slashes, which look like paths
seneh: ref 4: fix - commit dates and author dates differ after a rebase
seneh: ref 5: ok - merged branches are not always deleted on the remote
seneh: ref 6: warn - shallow clones hide history that age checks depend on
```
## Test suite

Each pitfall runs through main.py and must match a saved report byte for byte. Add both files for any bug you repair.

## Principles

All behaviour comes from switches; no settings file exists. Out of the box it is rigorous, and switches loosen it. Ordering is fixed to keep output steady.

## Releases

- 0.1.0: the initial version.

## More reading

- [How to use it](./USAGE.md): switches and return codes
- [How it is built](./DESIGN.md): scope and report format
- [Release notes](./CHANGELOG.md): per-version differences
- [Worked samples](./EXAMPLES.md): inputs with their output
- [Downloads](https://github.com/fehoz/seneh/releases) plus the [project wiki](https://github.com/fehoz/seneh/wiki)
