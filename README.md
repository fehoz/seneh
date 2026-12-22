# seneh

With a default limit of 6192 findings, seneh is a single-purpose Python program with no dependencies: point it at a path, read the short report, and use the exit status in scripts.



## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/seneh/releases) and [wiki](https://github.com/fehoz/seneh/wiki)

## Why

The tool exists because default branch names vary between main, master and others. A related trap is that tags can be lightweight or annotated, with different metadata.


## Overview

This repository holds seneh, a dependency-free Python helper that makes merge stats on Git repositories predictable.

seneh: compact git utility for merge stats (python)

- [FAQ](./FAQ.md): common questions about merge stats

## Install

```sh
pip install git+https://github.com/fehoz/seneh
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m seneh input.git
```

Or from code:

```python
from main import run

status = run(["--fix", "data.git"])
print(status)
```

Exit status is 0 when every ref passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N refs |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Branch names can contain slashes, which look like paths.
- Commit dates and author dates differ after a rebase.
- Merged branches are not always deleted on the remote.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams refs where the format allows, so memory stays roughly flat.

**Does it change my Git repositories?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed ref; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Default branch names vary between main, master and others. Tags can be lightweight or annotated, with different metadata. Branch names can contain slashes, which look like paths. Commit dates and author dates differ after a rebase. Merged branches are not always deleted on the remote. Shallow clones hide history that age checks depend on.

## Example report

```
seneh: ref 1: warn - default branch names vary between main, master and others
seneh: ref 2: warn - tags can be lightweight or annotated, with different metadat
seneh: ref 3: ok - branch names can contain slashes, which look like paths
seneh: ref 4: fix - commit dates and author dates differ after a rebase
seneh: ref 5: ok - merged branches are not always deleted on the remote
seneh: ref 6: warn - shallow clones hide history that age checks depend on
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
