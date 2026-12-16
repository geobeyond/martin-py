# martin-py

Serve [Martin](https://github.com/maplibre/martin) tile sources from Python, in-process.

`martin_py.TileServer` loads an ordinary Martin config, resolves every source once (exactly
like `martin` does at startup), and then answers what Martin's tile endpoints would, without
opening a network port or going through HTTP:

| Martin endpoint               | `martin_py.TileServer`                                   |
| ----------------------------- | -------------------------------------------------------- |
| `/catalog` (tiles)            | `catalog()` / `catalog_json()`                           |
| `/{source_ids}`               | `tilejson()` / `get_source_info()`                       |
| `/{source_ids}/{z}/{x}/{y}`   | `get_tile()` / `tile()`, async `aget_tile()` / `atile()` |

It binds the `TileServer` path of the [geobeyond/martin](https://github.com/geobeyond/martin/tree/main).

```python
import martin_py

server = martin_py.TileServer("martin-config.yaml")
# or: martin_py.TileServer.from_dict({"pmtiles": {"sources": {"world": "world.pmtiles"}}})
print(server.list_sources())

tilejson = server.tilejson("world", "https://example.com/tiles/world")
data, content_type, content_encoding = server.get_tile("world", 0, 0, 0)

# inside an asyncio event loop; the fetch runs on martin's own runtime
tile = await server.atile("world", 0, 0, 0)
```

`get_tile` returns the tile's bytes exactly as Martin would send them, so they are still
compressed when the source stores compressed tiles. It also returns the `Content-Type` and,
if there is one, the `Content-Encoding`. Empty bytes mean the source has no data for that
tile; Martin's HTTP server answers those requests with `204 No Content`.

Errors are subclasses of `martin_py.MartinError`: `ConfigError`, `UnknownSourceError`,
`TileRequestError` (a 4xx in Martin's terms) and `TileFetchError` (a 5xx). An impossible
`z/x/y` raises `ValueError`.

## Installation

martin-py is published on [PyPI](https://pypi.org/project/martin-py/):

```shell
uv add martin-py
```

```shell
pip install martin-py
```

Prebuilt wheels are available for CPython 3.11 and newer on Linux x86_64 and ARM64 (glibc 2.28 or
newer), macOS (Apple Silicon and Intel, 11.0 or newer) and Windows x86_64. They are built with the
`pmtiles`, `processing` (GeoJSON), `duckdb`, `postgres` and `mbtiles` source kinds. The same wheels
are also attached to each [GitHub release](https://github.com/geobeyond/martin-py/releases).

## Releasing

1. Bump `version` in `[workspace.package]` of `Cargo.toml` and update `CHANGELOG.md`.
2. Push a `v<version>` tag, e.g. `v0.1.3`. `.github/workflows/release.yml` runs the CI, checks
   that the tag matches the built version and that every platform was built, publishes to PyPI
   and then creates the GitHub release.

PyPI never accepts the same version twice, even after deleting it: fix a bad release with a new
version.

## Layout

The layout follows the example structure as from [mapli](https://github.com/geobeyond/mapli):

```
martin-py/
├── Cargo.toml          # workspace root + the PyO3 crate (`martin_py._core`), deliberately thin
├── src/lib.rs          #   argument conversion, GIL release, error mapping
├── martin-py-core/     # pure-Rust crate with all the logic, tested with `cargo test`
├── src/martin_py/      # the Python package: `__init__.py`, `_core.pyi` stubs, `py.typed`
├── tests/              # pytest suite + data fixtures copied from martin's tests/fixtures
├── examples/           # FastAPI tile API
└── docs/               # zensical site
```

## Building

martin is a crates.io dependency, pinned to an exact version in [Cargo.toml](Cargo.toml), so no
martin checkout is needed. To build against a local checkout instead, see the `[patch.crates-io]`
note next to the dependency.

```bash
uv sync                  # builds the extension (debug) into .venv, with the dev group
uv run pytest            # Python tests
cargo test               # Rust tests (martin-py-core)
```

The first build compiles DuckDB from source (the `duckdb` feature, martin's `unstable-duckdb`).
It takes several minutes; later builds reuse Cargo's cache.

### A wheel for another project (e.g. fastgeoapi)

```bash
uv run maturin build --release --compatibility linux
# -> target/wheels/martin_py-0.1.0-cp311-abi3-linux_x86_64.whl
```

The wheel uses the stable ABI (`abi3`, CPython ≥ 3.11), so a single file works for every
interpreter version. `--compatibility linux` keeps the platform tag fixed. Without it, the tag
follows the build host's glibc (e.g. `manylinux_2_39`), which changes the filename and breaks
consumers that pin the wheel by path. After a rebuild, reinstall the wheel in the consuming
project, because its contents and hash have changed:

```bash
cd ../fastgeoapi
uv lock --upgrade-package martin-py
uv sync --reinstall-package martin-py
```

### Source kinds

Cargo features select which source kinds are compiled in. The default is `pmtiles`,
`processing` (GeoJSON) and `duckdb`, which need no system libraries. `mbtiles`, `postgres`
and `cog` are available too:

```bash
VERSION=$(grep -m1 '^version = ' Cargo.toml | cut -d'"' -f2)
uv run maturin build --release --compatibility linux --features postgres,mbtiles \
    --out "target/wheels/martin-py-${VERSION}-wheel-linux"
# -> target/wheels/martin-py-0.1.0-wheel-linux/martin_py-0.1.0-cp311-abi3-linux_x86_64.whl
```

The output directory is named like the `martin-py-<version>-wheel-linux` artifact uploaded by CI.
The wheel file itself keeps maturin's standard name, which pip requires to install it.

At least one source-kind feature must be enabled.

## Debugging

- `RUST_LOG=martin=debug,martin_core=debug` shows martin's logs on stderr. It is read when
  `martin_py` is first imported.
