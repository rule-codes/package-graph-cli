# package-graph-cli

The package-graph command: lists, orders and checks the dependency graph of Swift packages

Class: composition.

Licence: AGPL 3.0 only, or the [commercial licence](https://rule.codes/licence), from €1,000 a year.

## Products

- `package-graph` (executable)

## Platforms

- macOS 27
- iOS 27
- tvOS 27
- watchOS 27
- visionOS 27

## Laws

- Every subcommand takes `--root`, the workspace folder, which is the current folder by default.
- `list`, `topo`, `cycles`, `scc`, `dot`, `dependents-of` and `dependencies-of` search two levels below the root. `trait-mismatches` and `rewrite` search three levels deep by default, and `--search-depth` changes that.
- `rewrite` is a dry run unless `--write` is given, requires `--organizations`, and versions to 0.0.100 by default. It exits with status 1 when a manifest could not be evaluated, read or written, or a branch dependency is left unreached. `trait-mismatches` exits with status 1 when a manifest could not be evaluated or a mismatch misses a dependency. A workspace error exits with 2, a cycle in `topo` with 3, and a usage error with 64.
- A negative `--depth` or `--search-depth` counts as zero.
