# packager-nfpm

[![Latest Release](https://img.shields.io/github/v/release/SemRels/packager-nfpm?label=version&color=blue)](https://github.com/SemRels/packager-nfpm/releases/latest)
[![CI](https://github.com/SemRels/packager-nfpm/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/packager-nfpm/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/packager-nfpm)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/packager-nfpm/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/packager-nfpm)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/packager-nfpm)](https://api.reuse.software/info/github.com/SemRels/packager-nfpm)

nFPM packager plugin for semrel. It creates Linux packages (`deb`, `rpm`, `apk`)
by invoking `nfpm package` during the release pipeline.

## Repository Layout

```text
cmd/plugin/              Plugin entry point
internal/plugin/         Business logic scaffold
internal/grpc/           gRPC transport scaffold
proto/v1                 Symlink to the SemRel protobuf contract
.github/workflows/       CI, release, and security automation
```

## Installation

```sh
semrel plugin install @semrel/packager-nfpm
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

Published binaries are distributed through releases and synchronized to
`registry.semrel.io`.

## Development

```bash
go build ./cmd/plugin
go test ./...
```

## Configuration

Configure in `.semrel.yaml`:

```yaml
plugins:
  - uses: "@semrel/packager-nfpm"
    phase: release
    args:
      config: packaging/nfpm.yaml
      target: dist/packages
      packagers: deb,rpm,apk
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `config` | `SEMREL_PLUGIN_CONFIG` | Optional | Path to the nFPM configuration file. | `nfpm.yaml` |
| `target` | `SEMREL_PLUGIN_TARGET` | Optional | Directory the packages are written to. | `dist` |
| `packagers` | `SEMREL_PLUGIN_PACKAGERS` | Optional | Comma-separated package formats to build. | `deb,rpm,apk` |

Release context:

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` / `SEMREL_NEXT_VERSION` | Required release version. |
| `SEMREL_DRY_RUN` | `true` prints the commands only. |

Dependencies:

- `nfpm` must be installed and available on `PATH`.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/packagers/packager-nfpm/
