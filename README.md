# uv 0.14.0 probe: diamond-dependency with wheel hashes

## Probe metadata

- Pattern: `diamond-dependency` (catalog), combined with
  `basic-pypi` and `dependency-groups-pep735` shapes
- PM: uv, release under test: 0.14.0 (`pm_version_tested`)
- Categories: storage_layout, checksum_signing, install_command
- Rationale: uv 0.14.0 makes the cache content-addressed (wheels
  keyed by content, ZIP validation rejects duplicate entries) and
  moves TLS trust to the system certificate store on macOS and
  Windows. Both are install-time behaviors; a static SCA resolver
  sees only the manifest, the lock and the per-file hashes.

## What is detectable statically

- `pyproject.toml`: PEP 621 `[project]`, PEP 735
  `[dependency-groups]`, `[tool.uv] required-version = ">=0.14.0"`
- `uv.lock`: registry packages, each with an sdist and a wheel
  entry carrying a `sha256:` hash
- Diamond shapes: `certifi` and `idna` are shared by `requests`
  and `httpx`; `urllib3` is shared by `requests` and the dev-only
  `types-requests`; `idna` is also reached via `anyio`

## Direct dependencies

- main: `httpx` 0.28.1, `requests` 2.32.5
- dev group: `pytest` 8.4.2, `types-requests` 2.32.4.20250913

## Expected shape

- Root `uv-cas-hashes-probe` (`source = { virtual = "." }`)
- `httpx` -> `anyio` (-> `idna`, `sniffio`), `certifi`,
  `httpcore` (-> `certifi`, `h11`), `idna`
- `requests` -> `certifi`, `charset-normalizer`, `idna`,
  `urllib3`
- `pytest` -> `iniconfig`, `packaging`, `pluggy`, `pygments`,
  `colorama` (marker `sys_platform == 'win32'`)
- `types-requests` -> `urllib3`
- 17 locked registry packages, one version each

## Python version detection

- Highest-precedence file: `.python-version` -> `3.13`
- Also present (lower precedence): `pyproject.toml`
  `[project] requires-python = ">=3.13"`; `uv.lock` header
  `requires-python = ">=3.13"`
- Mend will use: `3.13` from `.python-version`
- Cross-tool agreement: yes (`>=3.13` covers `3.13`)

## Mend config

Bucket B - no .whitesource (dynamic Python detection covers it;
uv tool itself not pinnable).

## Resolver notes (exploratory)

The cached UA `python.md` lists `poetry.lock` and `Pipfile.lock`
as lock files and does not mention `uv.lock` parsing. It mentions
only `MEND_SCA_UV_PROJECTS` filtering of uv-managed manifests.
How Mend derives the tree for this project (pyproject only, via
the pip path) is therefore unspecified, so treat results as
exploratory rather than regression-bound. A pyproject without
`[tool.poetry]` does not select the Poetry resolver.

## Known limitations of this fixture

- Hashes are SYNTHETIC. Registry fetches were out of scope, so
  each `sha256` is `sha256("synthetic:" + filename)`. They are
  well-formed (64 hex chars) but do not match PyPI files, and
  `uv sync --locked` or `uv sync --frozen` would fail hash
  verification. Regenerate with `uv lock` to get real hashes.
- File URLs use the legacy path form
  (`/packages/source/...`, `/packages/py3/...`), not the
  hash-addressed paths a real `uv lock` writes. `size` fields are
  omitted.
- Only the `py3-none-any` wheel (plus the sdist) is listed per
  package; a real lock lists every published wheel.
- Versions were chosen from memory of PyPI releases and were not
  checked against the registry.
- Not set in `[tool.uv]`: a TLS CA store setting
  (`tls-ca-store`, `system-certs`) and the index
  `ignore-file-sizes` flag. I could not confirm they are valid
  at pyproject level for 0.14.0, and no keys were invented. The
  TLS change is env/CLI level (`UV_TLS_CA_STORE`) and is not
  statically detectable.
