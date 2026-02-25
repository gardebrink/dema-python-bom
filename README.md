# dema-python-bom

Bill of Materials (BOM) for DEMA Python projects. Provides centralized, pinned dependency versions so consuming projects stay consistent without each one managing its own pins.

## Usage

Add `dema-python-bom` with the extras you need to your project's `pyproject.toml`:

```toml
dependencies = [
    "dema-python-bom[prefect,otel]",
    "dema-common-python",
]
```

## Available extras

| Extra      | Packages                                                                 |
|------------|--------------------------------------------------------------------------|
| `prefect`  | `prefect==3.6.18`                                                        |
| `otel`     | `opentelemetry-distro`, `opentelemetry-exporter-otlp`, `opentelemetry-sdk`, `opentelemetry-api`, `opentelemetry-instrumentation-system-metrics` |
| `pydantic` | `pydantic>=2.0.0`                                                        |
| `jwt`      | `pyjwt>=2.8.0`                                                          |

## Adding a new extra

1. Add the new group to `[project.optional-dependencies]` in `pyproject.toml`
2. Run `uv lock && uv sync`
3. Bump the version in both `pyproject.toml` and `src/dema_python_bom/__init__.py`
4. Open a PR
