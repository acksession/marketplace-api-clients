# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Mega-repo of generated marketplace API clients for EasyeSuite. One OpenAPI spec → one package. Currently Python only; TypeScript planned. Packages today: Target orders, sellers, taxonomy. Future: eBay, Amazon SP-API, Mirakl, Walmart.

## Layout

- `specs/<marketplace>/<spec>.yaml` — OpenAPI source of truth. **Do not hand-edit generated client code; edit the spec and regenerate.**
- `<marketplace>/<package>/` — generated client (e.g. `target/orders/target_orders_client/`). Each package is independently installable with its own `pyproject.toml` (hatchling build, deps: `certifi`, `six`, `python-dateutil`, `urllib3`).
- Generator: `openapitools/openapi-generator-cli` (Python target). Generated tree per package: `api/` (one module per tag), `models/` (one per schema), `rest.py`, `api_client.py`, `configuration.py`, `exceptions.py`.

## Regenerate a client

```bash
docker run --rm -v ${PWD}:/work openapitools/openapi-generator-cli generate \
    -i /work/specs/target/seller_orders-v1.yaml \
    -g python \
    -o /work/target/orders \
    --package-name target_orders_client \
    --additional-properties=projectName=target-orders-client,packageVersion=<new>
```

Bump version in `<marketplace>/<package>/pyproject.toml`, commit, tag.

## Release / tag scheme

Per-package tag: `<marketplace>-<package>-v<semver>` (e.g. `target-orders-v1.0.1`). Versions independent across packages. Consumers pin via git ref + `#subdirectory=<marketplace>/<package>` in PEP 508 URL.

```bash
git tag target-orders-v1.0.1 -m "fix: ..."
git push origin target-orders-v1.0.1
```

## Adding a new marketplace

1. Drop OpenAPI YAML(s) under `specs/<marketplace>/`.
2. Regen into `<marketplace>/<package>/`.
3. Copy `target/orders/pyproject.toml` as template; rename project + package.
4. Tag `<marketplace>-<package>-v1.0.0`, push.
5. Update Packages table in root `README.md`.

## Conventions

- Package name (Python): snake_case, `<marketplace>_<package>_client`. Project name (PyPI-style): kebab-case, `<marketplace>-<package>-client`.
- Spec filenames carry version suffix (`-v1`, `-v2`). Major version of spec drives major of package tag.
- License: Proprietary, Acksession internal.
